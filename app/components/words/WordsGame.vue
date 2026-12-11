<script setup lang="ts">
import type { Point } from "~/utils/boardGeometry";
import type { ScoredWord, SuggestionMode, Tile } from "~/utils/solver";

import { readBoardAtCorners, warmupOcr } from "~/composables/useOcr";
import { projectBoardPoint } from "~/utils/boardGeometry";
import { createBoardConsensus, createWordChangeMonitor, currentConfirmedBoard, hasEnoughReadableTiles } from "~/utils/consensus";
import { createSilentPathSequence, pathAnimationDuration, pathLineStyle } from "~/utils/pathAnimation";
import { predictPathPosition, suggestedWords } from "~/utils/solver";
import { createWordSpeech } from "~/utils/wordSpeech";

const { trie, error: dictionaryError, load: loadWords, remove: removeWord } = useWordList();
const { videoEl, canvasEl, ready: cameraReady, error: cameraError, start: startCamera, stop: stopCamera, captureFrame } = useCamera();
const { error: ocrError, detectGrid } = useOcr();
const consensus = createBoardConsensus();
const snapshotEl = ref<HTMLCanvasElement | null>(null);
const stageEl = ref<HTMLElement | null>(null);
const frozen = ref<{ width: number; height: number } | null>(null);

const speechEnabled = ref(false);
const speechSupported = ref(false);
const speechError = ref<string | null>(null);
const animatedWords = ref<number[]>([]);
const revealedWords = ref<number[]>([]);
const animationRun = ref(0);
const scanning = ref(false);
const processedSnapshots = ref(0);
const detection = ref<Point[] | null>(null);
const tiles = ref<Tile[][] | null>(null);
const selectedWords = ref<ScoredWord[]>([]);
const statusLine = ref("Starting…");
const lastSignature = ref("");
let lastSpokenSignature = "";
const colors = ["#ef4444", "#facc15", "#16a34a", "#3b82f6"];
const fallbackColor = "#000000";
let scanTimer: ReturnType<typeof setInterval> | null = null;
let refreshTimer: ReturnType<typeof setTimeout> | null = null;
let completionTimer: ReturnType<typeof setTimeout> | null = null;
let animationEndsAt = 0;
let playbackActive = false;
let refreshDue = false;
let revision = 0;
// Silent "time running out" cue: 125s after the camera reports ready (the
// game clock starts at camera-ready, permission accepted and stream live),
// flash the stage background red twice over 300 ms. No audio, so no priming needed.
const TIME_WARNING_MS = 125_000;
const TIME_WARNING_FLASH_MS = 300;
let timeWarningTimer: ReturnType<typeof setTimeout> | null = null;
let timeWarningFlashTimer: ReturnType<typeof setTimeout> | null = null;
const timeWarningFlashing = ref(false);
let working = false;
let pending: { frame: HTMLCanvasElement; revision: number } | null = null;
let monitor: ReturnType<typeof createWordChangeMonitor> | null = null;
let speech: ReturnType<typeof createWordSpeech<SpeechSynthesisUtterance>> | null = null;
const silentSequence = createSilentPathSequence(animateWord, finishPlayback);
// One scratch canvas reused across scan ticks: captureSnapshot draws the
// camera frame straight in at the scale detectGrid consumes, replacing the
// old fresh-canvas-per-tick plus detectGrid's own second downscale copy.
let scanCanvas: HTMLCanvasElement | null = null;
let scanContext: CanvasRenderingContext2D | null = null;

function onVoicesChanged() {
  speech?.warmVoice();
}

function animateWord(index: number) {
  const word = selectedWords.value[index];
  if (word && !animatedWords.value.includes(index)) {
    animatedWords.value = [...animatedWords.value, index];
    animationEndsAt = Math.max(animationEndsAt, Date.now() + pathAnimationDuration(word.word) + 50);
    setTimeout(() => {
      if (animatedWords.value.includes(index) && !revealedWords.value.includes(index))
        revealedWords.value = [...revealedWords.value, index];
    }, pathAnimationDuration(word.word) + 50);
  }
}

function finishPlayback() {
  playbackActive = false;
  if (refreshDue && frozen.value && scanning.value) {
    resetBoard();
    captureSnapshot();
  }
}

function finishSpokenPlayback(success: boolean) {
  if (!success) {
    startPlayback(false);
    return;
  }
  const remaining = Math.max(0, animationEndsAt - Date.now());
  if (!remaining) {
    finishPlayback();
    return;
  }
  completionTimer = setTimeout(() => {
    completionTimer = null;
    finishPlayback();
  }, remaining);
}

function stopSpeech() {
  silentSequence.stop();
  if (completionTimer !== null)
    clearTimeout(completionTimer);
  completionTimer = null;
  animationEndsAt = 0;
  playbackActive = false;
  speech?.stop();
  animatedWords.value = [];
  revealedWords.value = [];
}

function startPlayback(spoken: boolean) {
  stopSpeech();
  animationRun.value++;
  playbackActive = true;
  if (spoken && speech) {
    speechError.value = null;
    animateWord(0);
    speech.speak(selectedWords.value);
    lastSpokenSignature = lastSignature.value;
  }
  else {
    silentSequence.start(selectedWords.value.map(word => word.word));
  }
}

function resetBoard() {
  clearRefreshTimer();
  stopSpeech();
  refreshDue = false;
  lastSpokenSignature = "";
  revision++;
  pending = null;
  consensus.reset();
  frozen.value = null;
  monitor = null;
  detection.value = null;
  tiles.value = null;
  selectedWords.value = [];
  lastSignature.value = "";
  statusLine.value = "Looking for board…";
}

function clearRefreshTimer() {
  if (refreshTimer !== null)
    clearTimeout(refreshTimer);
  refreshTimer = null;
}

function clearTimeWarning() {
  if (timeWarningTimer !== null)
    clearTimeout(timeWarningTimer);
  timeWarningTimer = null;
  if (timeWarningFlashTimer !== null)
    clearTimeout(timeWarningFlashTimer);
  timeWarningFlashTimer = null;
  timeWarningFlashing.value = false;
}

function scheduleTimeWarning() {
  clearTimeWarning();
  timeWarningTimer = setTimeout(() => {
    timeWarningTimer = null;
    timeWarningFlashing.value = true;
    timeWarningFlashTimer = setTimeout(() => {
      timeWarningFlashTimer = null;
      timeWarningFlashing.value = false;
    }, TIME_WARNING_FLASH_MS);
  }, TIME_WARNING_MS);
}

function scheduleBoardRefresh() {
  clearRefreshTimer();
  refreshTimer = setTimeout(() => {
    refreshTimer = null;
    if (playbackActive) {
      refreshDue = true;
    }
    else {
      resetBoard();
      captureSnapshot();
    }
  }, 2500);
}

function toggleSpeech() {
  if (!speech)
    return;
  speechEnabled.value = !speechEnabled.value;
  persistSettings();
  speechError.value = null;
  if (!speechEnabled.value) {
    stopSpeech();
    lastSpokenSignature = "";
    if (frozen.value)
      startPlayback(false);
    return;
  }
  if (frozen.value && selectedWords.value.length) {
    startPlayback(true);
  }
  else {
    // Real utterance inside the tap gesture: satisfies autoplay policies so
    // later timer-triggered playback after a refresh is allowed to sound.
    speech.enable();
  }
}

const settingsOpen = ref(false);

const SETTINGS_COOKIE = "words-settings-v1";
const COOKIE_MAX_AGE = "path=/; max-age=31536000; samesite=strict";

type PersistedSettings = { suggestion: SuggestionMode; speech: boolean; camera: boolean };

const suggestionMode = ref<SuggestionMode>("score");
const cameraWanted = ref(false);
let cameraStarted = false;

function readSettingsCookie(): PersistedSettings | null {
  try {
    const raw = document.cookie
      .split("; ")
      .find(row => row.startsWith(`${SETTINGS_COOKIE}=`))
      ?.split("=")[1];
    if (!raw)
      return null;
    const parsed = JSON.parse(decodeURIComponent(raw));
    const suggestion = parsed.suggestion === "longest" ? "longest" : "score";
    return {
      suggestion,
      speech: parsed.speech === true,
      camera: parsed.camera === true,
    };
  }
  catch {
    return null;
  }
}

function persistSettings() {
  const value = encodeURIComponent(JSON.stringify({
    suggestion: suggestionMode.value,
    speech: speechEnabled.value,
    camera: cameraWanted.value,
  } satisfies PersistedSettings));
  document.cookie = `${SETTINGS_COOKIE}=${value}; ${COOKIE_MAX_AGE}`;
}

const wordToRemove = ref("");
const removingWord = ref(false);
const removeWordMessage = ref<string | null>(null);

async function submitRemoveWord() {
  const word = wordToRemove.value.trim().toLowerCase();
  if (!word || removingWord.value)
    return;
  removingWord.value = true;
  removeWordMessage.value = null;
  try {
    const result = await removeWord(word);
    removeWordMessage.value = result.persisted === "github"
      ? `Removed "${word}" from the dictionary.`
      : (result.message ?? `Removed "${word}" for this session.`);
    if (result.removed) {
      wordToRemove.value = "";
      lastSignature.value = "";
      if (tiles.value) {
        solveCurrent(tiles.value);
        if (frozen.value && selectedWords.value.length) {
          monitor = createWordChangeMonitor(tiles.value, selectedWords.value);
          startPlayback(speechEnabled.value && !!speech);
        }
        else if (frozen.value) {
          resetBoard();
          captureSnapshot();
        }
      }
    }
  }
  finally {
    removingWord.value = false;
  }
}

function solveCurrent(board: Tile[][]) {
  tiles.value = board;
  if (!trie.value)
    return;
  const signature = board.flat().map(tile => tile.letter).join("|");
  if (signature === lastSignature.value)
    return;
  lastSignature.value = signature;
  selectedWords.value = suggestedWords(board, trie.value, suggestionMode.value).slice(0, 4);
}

function applySuggestionMode(mode: SuggestionMode) {
  suggestionMode.value = mode;
  persistSettings();
  if (!tiles.value || !trie.value)
    return;
  selectedWords.value = suggestedWords(tiles.value, trie.value, mode).slice(0, 4);
  if (frozen.value && selectedWords.value.length) {
    monitor = createWordChangeMonitor(tiles.value, selectedWords.value);
    startPlayback(speechEnabled.value && !!speech);
  }
}

/**
 * Draw every remaining word where its letters WILL sit when it is that word's
 * turn, applying gravity from the words played before it. New letters entering
 * from the top keep their predicted (blank) positions, so lines aim at where
 * tiles land rather than where they currently are.
 */
const paths = computed(() => {
  if (!detection.value || !tiles.value)
    return [];
  const corners = detection.value;
  return selectedWords.value.map((word, index) =>
    predictPathPosition(word.path, selectedWords.value.slice(0, index).map(previous => previous.path))
      .map(step => projectBoardPoint(corners, (step.col + 0.5) / 4, (step.row + 0.5) / 4)));
});

function colorAt(index: number): string {
  return colors[index] ?? fallbackColor;
}

/**
 * Zoom the stage so the detected board's bounding box fills the view while
 * the board stays fully visible (contain). The same style is applied to the
 * video, the locked snapshot, and the SVG overlay (all absolute inset-0 with
 * "meet"), so a shared centered scale keeps lines pixel-perfect on the board.
 * Translation is rounded to whole CSS pixels so video/canvas/SVG can't drift
 * apart by fractional anti-aliasing. Changes are smoothed with a deadband and
 * eased transitions to keep the live feed from jittering during scanning.
 */
const ZOOM_MARGIN = 1.08;
const ZOOM_MAX_SCALE = 4;

type ZoomTarget = { scale: number; ratioX: number; ratioY: number };
const zoomCurrent = ref<ZoomTarget | null>(null);
const zoomStyle = ref("scale(1)");
let zoomAnimation: number | null = null;
let zoomFrom: { target: ZoomTarget; started: number } | null = null;

const zoomEaseMs = 260;

function clamp(value: number, min: number, max: number): number {
  return Math.min(max, Math.max(min, value));
}

function cancelZoomAnimation() {
  if (zoomAnimation !== null)
    cancelAnimationFrame(zoomAnimation);
  zoomAnimation = null;
  zoomFrom = null;
}

function renderZoom(target: ZoomTarget) {
  const container = stageEl.value;
  const frame = canvasEl.value;
  if (!container || !frame || !frame.width || !frame.height) {
    zoomStyle.value = "scale(1)";
    return;
  }
  const fit = Math.min(container.clientWidth / frame.width, container.clientHeight / frame.height);
  if (!fit) {
    zoomStyle.value = "scale(1)";
    return;
  }
  const viewW = container.clientWidth / fit;
  const viewH = container.clientHeight / fit;
  const scale = target.scale;
  const maxOffsetX = Math.max(0, (frame.width * scale - viewW) / 2);
  const maxOffsetY = Math.max(0, (frame.height * scale - viewH) / 2);
  const offsetX = clamp(target.ratioX * frame.width * scale - (frame.width * scale) / 2, -maxOffsetX, maxOffsetX);
  const offsetY = clamp(target.ratioY * frame.height * scale - (frame.height * scale) / 2, -maxOffsetY, maxOffsetY);
  const tx = Math.round((-offsetX) * fit);
  const ty = Math.round((-offsetY) * fit);
  const s = Math.round(scale * 1000) / 1000;
  zoomStyle.value = tx === 0 && ty === 0 && s === 1 ? "scale(1)" : `translate(${tx}px, ${ty}px) scale(${s})`;
}

function computeZoomTarget(): ZoomTarget | null {
  const frame = canvasEl.value;
  if (!detection.value || !frame || !frame.width || !frame.height)
    return null;
  const xs = detection.value.map(p => p.x);
  const ys = detection.value.map(p => p.y);
  const boxW = Math.max(...xs) - Math.min(...xs);
  const boxH = Math.max(...ys) - Math.min(...ys);
  if (boxW <= 0 || boxH <= 0)
    return null;
  const container = stageEl.value;
  if (!container || !container.clientWidth || !container.clientHeight)
    return null;
  const fit = Math.min(container.clientWidth / frame.width, container.clientHeight / frame.height);
  if (!fit)
    return null;
  const viewW = container.clientWidth / fit;
  const viewH = container.clientHeight / fit;
  const scale = clamp(Math.min(viewW / (boxW * ZOOM_MARGIN), viewH / (boxH * ZOOM_MARGIN)), 1, ZOOM_MAX_SCALE);
  return {
    scale,
    ratioX: (Math.min(...xs) + boxW / 2) / frame.width,
    ratioY: (Math.min(...ys) + boxH / 2) / frame.height,
  };
}

function easeInOut(t: number): number {
  return t < 0.5 ? 2 * t * t : -1 + (4 - 2 * t) * t;
}

function animateZoom(from: ZoomTarget, to: ZoomTarget) {
  cancelZoomAnimation();
  const started = performance.now();
  zoomFrom = { target: from, started };
  const step = (now: number) => {
    const progress = clamp((now - started) / zoomEaseMs, 0, 1);
    const eased = easeInOut(progress);
    zoomCurrent.value = {
      scale: from.scale + (to.scale - from.scale) * eased,
      ratioX: from.ratioX + (to.ratioX - from.ratioX) * eased,
      ratioY: from.ratioY + (to.ratioY - from.ratioY) * eased,
    };
    renderZoom(zoomCurrent.value);
    if (progress < 1) {
      zoomAnimation = requestAnimationFrame(step);
    }
    else {
      zoomAnimation = null;
      zoomFrom = null;
    }
  };
  zoomAnimation = requestAnimationFrame(step);
}

watch([detection, frozen], () => {
  const target = computeZoomTarget();
  if (!target) {
    cancelZoomAnimation();
    zoomCurrent.value = null;
    renderZoom({ scale: 1, ratioX: 0.5, ratioY: 0.5 });
    return;
  }
  const current = zoomCurrent.value;
  if (!current) {
    zoomCurrent.value = target;
    renderZoom(target);
    return;
  }
  // Deadband: ignore sub-percent jitter once settled; ease toward real moves.
  if (Math.abs(target.scale - current.scale) / current.scale < 0.01
    && Math.abs(target.ratioX - current.ratioX) < 0.005
    && Math.abs(target.ratioY - current.ratioY) < 0.005
    && !zoomFrom) {
    return;
  }
  if (frozen.value) {
    // Snap instantly on lock so the frozen frame never drifts.
    cancelZoomAnimation();
    zoomCurrent.value = target;
    renderZoom(target);
    return;
  }
  animateZoom({ ...current }, target);
}, { deep: true });

let zoomResizeObserver: ResizeObserver | null = null;

onMounted(() => {
  if (stageEl.value) {
    zoomResizeObserver = new ResizeObserver(() => renderZoom(zoomCurrent.value ?? { scale: 1, ratioX: 0.5, ratioY: 0.5 }));
    zoomResizeObserver.observe(stageEl.value);
  }
});

onUnmounted(() => {
  cancelZoomAnimation();
  clearTimeWarning();
  zoomResizeObserver?.disconnect();
  zoomResizeObserver = null;
});

function lockSnapshot(frame: HTMLCanvasElement, board: Tile[][]) {
  const canvas = snapshotEl.value;
  if (!canvas) {
    statusLine.value = "Unable to display snapshot";
    return;
  }
  canvas.width = frame.width;
  canvas.height = frame.height;
  const context = canvas.getContext("2d");
  if (!context) {
    statusLine.value = "Unable to display snapshot";
    return;
  }
  context.drawImage(frame, 0, 0);
  frozen.value = { width: frame.width, height: frame.height };
  monitor = createWordChangeMonitor(board, selectedWords.value);
  statusLine.value = selectedWords.value.length > 2
    ? "Board locked — refreshing shortly or when a suggested word changes"
    : `Board locked — refreshing shortly (0/${selectedWords.value.length} suggested words changed)`;
  scheduleBoardRefresh();
  startPlayback(speechEnabled.value && !!speech && lastSpokenSignature !== lastSignature.value);
}

function startScanning() {
  if (scanTimer)
    return;
  scanning.value = true;
  scanTimer = setInterval(captureSnapshot, 250);
  if (frozen.value)
    scheduleBoardRefresh();
}

function stopScanning() {
  if (scanTimer)
    clearInterval(scanTimer);
  scanTimer = null;
  clearRefreshTimer();
  refreshDue = false;
  scanning.value = false;
  revision++;
  pending = null;
}

function captureSnapshot() {
  if (!cameraReady.value)
    return;
  // Nothing to do during playback: the word-change monitor resumes once
  // finishPlayback runs, and the board is a frozen snapshot on screen anyway.
  if (playbackActive)
    return;
  const source = captureFrame();
  if (!source)
    return;
  // Downscale straight into the reused scan canvas — detectGrid only ever
  // works at <=1600px, and processSnapshots+lockSnapshot run synchronously
  // after each tick, before the next tick can overwrite the buffer.
  const scale = Math.min(1, 1600 / Math.max(source.width, source.height));
  const width = Math.round(source.width * scale);
  const height = Math.round(source.height * scale);
  if (!width || !height)
    return;
  if (!scanCanvas)
    scanCanvas = document.createElement("canvas");
  if (scanCanvas.width !== width || scanCanvas.height !== height) {
    scanCanvas.width = width;
    scanCanvas.height = height;
    scanContext = null;
  }
  scanContext ??= scanCanvas.getContext("2d");
  if (!scanContext) {
    statusLine.value = "Unable to capture snapshot";
    return;
  }
  scanContext.drawImage(source, 0, 0, width, height);
  pending = { frame: scanCanvas, revision };
  void processSnapshots();
}

async function processSnapshots() {
  if (working)
    return;
  working = true;
  try {
    while (pending) {
      const snapshot: { frame: HTMLCanvasElement; revision: number } = pending;
      pending = null;
      // Locked fast path: warp straight through the trusted corners from the
      // current lock instead of re-running the ~300-500ms contour pass every
      // tick. Falls back to full detection when the locked read comes back
      // obstructed or disagrees with the committed board (i.e. the board
      // moved or the user's hand is in the way).
      let result: Awaited<ReturnType<typeof detectGrid>> = null;
      if (frozen.value && detection.value) {
        const fast = await readBoardAtCorners(snapshot.frame, detection.value);
        if (fast && !fast.obstructed) {
          const lockedFlat = tiles.value?.flat().map(tile => tile.letter) ?? [];
          const agreed = fast.tiles.flat().every((tile, index) =>
            !lockedFlat[index] || tile.letter === lockedFlat[index]);
          if (agreed)
            result = fast;
        }
        // Contour re-verify every ~2s while locked so a board nudged JUST far
        // enough to keep letters readable (but shifted off the overlay) still
        // refreshes the corners instead of drifting forever.
        if (!result && processedSnapshots.value % 8 !== 0) {
          consensus.interrupt();
          statusLine.value = "Re-finding board…";
          continue;
        }
      }
      result ??= await detectGrid(snapshot.frame);
      if (snapshot.revision !== revision)
        continue;
      processedSnapshots.value++;
      if (!result) {
        consensus.reset();
        if (frozen.value) {
          statusLine.value = ocrError.value ? "Scan failed — keeping snapshot" : "Board not visible — keeping snapshot";
          continue;
        }
        tiles.value = null;
        selectedWords.value = [];
        lastSignature.value = "";
        detection.value = null;
        statusLine.value = ocrError.value ? "Scan failed" : "Board not visible";
        continue;
      }
      if (result.obstructed) {
        consensus.interrupt();
        statusLine.value = frozen.value ? "Board obstructed — keeping snapshot" : "Board obstructed — waiting for a clear view";
        continue;
      }
      if (frozen.value && !hasEnoughReadableTiles(result.tiles)) {
        consensus.interrupt();
        statusLine.value = "Waiting for a clear, readable board — keeping snapshot";
        continue;
      }
      let board = consensus.update(result.tiles);
      if (monitor) {
        const progress = monitor.update(board, result.tiles);
        if (!progress.complete) {
          statusLine.value = progress.total > 2
            ? "Board locked — refreshing shortly or when a suggested word changes"
            : `Board locked — refreshing shortly (${progress.count}/${progress.total} suggested words changed)`;
          continue;
        }
        clearRefreshTimer();
        refreshDue = false;
        stopSpeech();
        lastSpokenSignature = "";
        monitor = null;
        frozen.value = null;
        consensus.reset();
        board = consensus.update(result.tiles);
      }
      detection.value = result.corners;
      const currentBoard = currentConfirmedBoard(board, result.tiles);
      solveCurrent(currentBoard);
      const count = currentBoard.flat().filter(tile => tile.letter).length;
      statusLine.value = `Reading board: ${count}/16 confirmed`;
      if (hasEnoughReadableTiles(currentBoard) && selectedWords.value.length)
        lockSnapshot(snapshot.frame, currentBoard);
    }
  }
  finally {
    working = false;
  }
}

function visibilityChanged() {
  if (document.hidden)
    stopScanning();
  else
    startScanning();
}

onMounted(async () => {
  // Warm the OpenCV WASM and Tesseract pool while the user deals with the
  // camera permission prompt, then pin one worker's canvas in memory.
  warmupOcr();
  scanCanvas = document.createElement("canvas");
  // Migrate from the legacy single-purpose suggestion cookie.
  if (document.cookie.includes("words-suggestion-mode="))
    document.cookie = "words-suggestion-mode=; path=/; max-age=0";
  const saved = readSettingsCookie();
  suggestionMode.value = saved?.suggestion ?? "score";
  cameraWanted.value = saved?.camera === true;
  // Sound defaults to ON unless the cookie explicitly opted out.
  speechEnabled.value = saved?.speech !== false;
  if (!cameraWanted.value) {
    statusLine.value = "Tap the camera button to start the camera";
  }
  else if (typeof navigator.permissions?.query === "function") {
    try {
      const result = await navigator.permissions.query({ name: "camera" as PermissionName });
      if (result.state !== "granted")
        statusLine.value = "Tap anywhere once to restart the camera";
    }
    catch {
      // Permissions API unavailable; camera start is attempted on first tap.
    }
  }
  if ("speechSynthesis" in window && window.speechSynthesis
    && typeof window.speechSynthesis.speak === "function"
    && typeof window.speechSynthesis.cancel === "function"
    && typeof window.SpeechSynthesisUtterance === "function") {
    speech = createWordSpeech(
      window.speechSynthesis,
      text => new SpeechSynthesisUtterance(text),
      message => speechError.value = message,
      animateWord,
      finishSpokenPlayback,
    );
    speechSupported.value = true;
    window.speechSynthesis.addEventListener?.("voiceschanged", onVoicesChanged);
    // Fire speech.enable() on mount so cookie-restored or default-on speech
    // actually primes the browser's autoplay stack. Silent if the browser
    // still gates timer-driven speech behind a user gesture — the
    // handleStagePointerDown priming below remains as the backup path.
    // Don't set speechPrimed here: if this utterance is blocked, we want the
    // first real pointerdown to retry the priming.
    if (speechEnabled.value)
      speech.enable();
  }
  else {
    speechError.value = "Text-to-speech is not supported in this browser.";
  }
  document.addEventListener("visibilitychange", visibilityChanged);
  await loadWords();
  if (cameraWanted.value)
    void startCameraOnce();
  else
    startScanning();
});

async function startCameraOnce(): Promise<boolean> {
  if (cameraStarted)
    return cameraReady.value;
  cameraStarted = true;
  await startCamera();
  if (cameraReady.value) {
    cameraWanted.value = true;
    persistSettings();
    startScanning();
    scheduleTimeWarning();
    return true;
  }
  cameraStarted = false;
  statusLine.value = "Camera blocked — tap anywhere to retry";
  return false;
}

let speechPrimed = false;

function handleStagePointerDown() {
  // Prime speechSynthesis autoplay permission on the first real user tap so
  // that timer-driven speech after a page refresh is not blocked by the
  // browser. SpeechSynthesis requires at least one utterance triggered by a
  // user gesture before it will play from a timer.
  if (!speechPrimed && speech && speechEnabled.value) {
    speechPrimed = true;
    speech.enable();
  }
  if (cameraWanted.value && !cameraReady.value)
    void startCameraOnce();
}

function toggleCamera() {
  if (cameraWanted.value) {
    cameraWanted.value = false;
    persistSettings();
    stopSpeech();
    stopScanning();
    stopCamera();
    resetBoard();
    statusLine.value = "Camera off — tap the camera button to start the camera";
  }
  else {
    cameraWanted.value = true;
    persistSettings();
    void startCameraOnce();
  }
}

onUnmounted(() => {
  stopSpeech();
  if (speechSupported.value && window.speechSynthesis)
    window.speechSynthesis.removeEventListener?.("voiceschanged", onVoicesChanged);
  document.removeEventListener("visibilitychange", visibilityChanged);
  stopScanning();
  stopCamera();
});
</script>

<template>
  <div class="flex h-full w-full min-h-0 flex-col">
    <div class="flex shrink-0 items-center justify-between px-2 pt-1">
      <h1 class="text-xl font-bold">
        Words
      </h1>
      <div class="flex gap-2 items-center">
        <span v-if="scanning" class="loading loading-spinner loading-sm text-primary" />
        <button
          class="btn btn-sm btn-ghost"
          :title="cameraWanted ? 'Turn camera off' : 'Turn camera on'"
          aria-label="Toggle camera"
          :aria-pressed="cameraWanted"
          @click="toggleCamera"
        >
          <Icon :name="cameraWanted ? 'tabler:camera' : 'tabler:camera-off'" />
        </button>
        <button
          class="btn btn-sm btn-ghost"
          :title="speechEnabled ? 'Mute spoken words' : 'Enable spoken words'"
          aria-label="Read words aloud"
          :aria-pressed="speechEnabled"
          :disabled="!speechSupported"
          @click="toggleSpeech"
        >
          <Icon :name="speechEnabled ? 'tabler:volume' : 'tabler:volume-off'" />
        </button>
        <div class="relative">
          <button
            class="btn btn-sm btn-ghost"
            title="Settings"
            aria-label="Settings"
            :aria-expanded="settingsOpen"
            @click.stop="settingsOpen = !settingsOpen"
          >
            <Icon name="tabler:settings" />
          </button>
          <button
            v-if="settingsOpen"
            class="fixed inset-0 z-40 cursor-default bg-transparent"
            aria-label="Close settings"
            @click="settingsOpen = false"
          />
          <div
            v-if="settingsOpen"
            class="absolute right-0 top-full z-50 mt-1 w-64 rounded-lg border-2 border-base-300 bg-base-200 p-2 shadow-lg"
          >
            <p class="text-sm font-semibold">
              Suggest
            </p>
            <div class="mt-1 grid grid-cols-2 gap-1">
              <button
                type="button"
                class="btn btn-sm"
                :class="suggestionMode === 'score' ? 'btn-primary' : 'btn-ghost'"
                :aria-pressed="suggestionMode === 'score'"
                @click="applySuggestionMode('score')"
              >
                Best scoring
              </button>
              <button
                type="button"
                class="btn btn-sm"
                :class="suggestionMode === 'longest' ? 'btn-primary' : 'btn-ghost'"
                :aria-pressed="suggestionMode === 'longest'"
                @click="applySuggestionMode('longest')"
              >
                Longest words
              </button>
            </div>
            <div class="divider my-2" />
            <p class="text-sm font-semibold">
              Remove a word
            </p>
            <form class="mt-1 flex gap-1" @submit.prevent="submitRemoveWord">
              <input
                v-model="wordToRemove"
                type="text"
                class="input input-sm min-w-0 flex-1"
                placeholder="word"
                autocapitalize="off"
                autocomplete="off"
                spellcheck="false"
                :disabled="removingWord"
              >
              <button type="submit" class="btn btn-sm btn-primary" :disabled="removingWord || !wordToRemove.trim()">
                <span v-if="removingWord" class="loading loading-spinner loading-xs" />
                Remove
              </button>
            </form>
            <p v-if="removeWordMessage" class="mt-1 text-xs text-base-content/70" role="status">
              {{ removeWordMessage }}
            </p>
          </div>
        </div>
      </div>
    </div>

    <div class="flex flex-1 min-h-0 flex-col">
      <div class="flex flex-1 min-h-0 min-w-0 flex-col">
        <div ref="stageEl" class="relative flex-1 min-h-0 overflow-hidden bg-black" @pointerdown="handleStagePointerDown">
          <video
            ref="videoEl"
            autoplay
            playsinline
            muted
            class="absolute inset-0 h-full w-full object-contain"
            :class="{ 'pointer-events-none': frozen }"
            :style="{ transform: zoomStyle, transformOrigin: 'center center' }"
          />
          <canvas
            v-show="frozen"
            ref="snapshotEl"
            class="absolute inset-0 h-full w-full bg-black object-contain"
            aria-label="Locked board snapshot"
            :style="{ transform: zoomStyle, transformOrigin: 'center center' }"
          />
          <canvas ref="canvasEl" class="hidden" />
          <svg
            v-if="detection"
            class="absolute inset-0 w-full h-full pointer-events-none"
            :viewBox="`0 0 ${frozen?.width || canvasEl?.width || 1} ${frozen?.height || canvasEl?.height || 1}`"
            preserveAspectRatio="xMidYMid meet"
            :style="{ transform: zoomStyle, transformOrigin: 'center center' }"
          >
            <polygon
              :points="detection.map(p => `${p.x},${p.y}`).join(' ')"
              fill="none"
              stroke="lime"
              stroke-width="3"
              opacity="0.7"
            />
            <template v-for="(path, index) in paths" :key="index">
              <template v-if="revealedWords.includes(index) && !animatedWords.includes(index)">
                <line
                  v-for="(point, i) in path.slice(1)"
                  :key="i"
                  :x1="path[i]!.x"
                  :y1="path[i]!.y"
                  :x2="point.x"
                  :y2="point.y"
                  :stroke="colorAt(index)"
                  stroke-width="12"
                  stroke-linecap="round"
                />
                <rect
                  v-if="path[0]"
                  :x="path[0].x - 40"
                  :y="path[0].y - 40"
                  width="80"
                  height="80"
                  rx="12"
                  :fill="colorAt(index)"
                  stroke="white"
                  stroke-width="3"
                />
              </template>
            </template>
            <template v-for="(path, index) in paths" :key="`animation-${animationRun}-${index}`">
              <template v-if="animatedWords.includes(index)">
                <line
                  v-for="(point, i) in path.slice(1)"
                  :key="i"
                  :x1="path[i]!.x"
                  :y1="path[i]!.y"
                  :x2="point.x"
                  :y2="point.y"
                  :stroke="colorAt(index)"
                  :style="pathLineStyle(selectedWords[index]!.word, path.length - 1, i, path[i]!, point)"
                  stroke-width="12"
                  stroke-linecap="round"
                />
                <rect
                  v-if="path[0]"
                  :x="path[0].x - 40"
                  :y="path[0].y - 40"
                  width="80"
                  height="80"
                  rx="12"
                  :fill="colorAt(index)"
                  stroke="white"
                  stroke-width="3"
                />
              </template>
              <rect
                v-else
                :key="`placeholder-${index}`"
                :x="-10"
                :y="-10"
                width="0"
                height="0"
              />
            </template>
          </svg>

          <div
            v-if="selectedWords.length"
            class="pointer-events-none absolute inset-x-0 z-10 flex translate-y-[50px] flex-col items-center gap-1 bg-black/70 px-3 pb-2 pt-2 backdrop-blur-[2px] bottom-[19%]"
            aria-label="Suggested words"
          >
            <div class="flex w-full flex-wrap items-baseline justify-center gap-x-6 gap-y-1">
              <span
                v-for="(word, i) in selectedWords"
                :key="`${word.word}-${i}`"
                class="text-4xl font-black uppercase leading-none tracking-wide"
                :style="{ color: colorAt(i), textShadow: '0 1px 2px rgba(0,0,0,0.9), 0 0 1px rgba(0,0,0,0.9)' }"
              >{{ word.word }}</span>
            </div>
          </div>
        </div>

        <div class="flex shrink-0 flex-wrap justify-center gap-x-3 bg-base-100 py-0.5 text-center text-xs text-base-content/70">
          <span>{{ statusLine }}</span>
          <span>Processed snapshots: {{ processedSnapshots }}</span>
          <span v-if="tiles" class="font-mono" aria-label="Confirmed board">
            {{ tiles.map(row => row.map(tile => tile.letter === "Q" ? "QU" : tile.letter || "?").join(" ")).join(" / ") }}
          </span>
        </div>
        <div v-if="cameraError || ocrError || dictionaryError || speechError" class="shrink-0 max-h-[20dvh] overflow-y-auto text-sm">
          <div v-if="cameraError" class="alert alert-error py-1">
            {{ cameraError }}
          </div>
          <div v-if="ocrError" class="alert alert-error py-1">
            {{ ocrError }}
          </div>
          <div v-if="dictionaryError" class="alert alert-error py-1">
            Dictionary: {{ dictionaryError }}
          </div>
          <div v-if="speechError" class="alert alert-error py-1" role="status">
            {{ speechError }}
          </div>
        </div>
      </div>
    </div>
    <div
      v-if="timeWarningFlashing"
      class="time-warning-flash pointer-events-none fixed inset-0 z-60"
      aria-hidden="true"
    />
  </div>
</template>

<style>
.time-warning-flash {
  background: rgb(239 68 68 / 0.35);
  animation: time-warning-blink 0.15s ease-in-out 2;
}

@keyframes time-warning-blink {
  0%,
  100% {
    opacity: 0;
  }
  50% {
    opacity: 1;
  }
}

@keyframes draw-path-line {
  to {
    stroke-dashoffset: 0;
  }
}
</style>
