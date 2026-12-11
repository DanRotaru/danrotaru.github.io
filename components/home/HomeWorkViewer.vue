<!--
  Expanded view of a project card: the card's bezel morphs (FLIP, Web
  Animations) from its spot on the page into a centred card 80% of the
  viewport wide (near full width on phones), over a blurred backdrop, and
  morphs back on close. Built on a modal <dialog> (focus trap, Escape) and
  teleported to <body> so it doesn't inherit the card's hover effects.
  Swipe / arrow keys / buttons page through the screenshots.
-->
<script setup lang="ts">
type Shot = { src: string; alt: string; width: number; height: number };

const props = defineProps<{
  title: string;
  shots: Shot[];
  /** Card gradient shown while the card morphs. */
  gradient?: string;
  /** Screenshot to open on. */
  start?: number;
  /** Element the card morphs out of / back into (the card's bezel). */
  origin?: HTMLElement | null;
}>();

/** Stays true until the close animation has finished. */
const open = defineModel<boolean>("open", { required: true });

const dialog = ref<HTMLDialogElement | null>(null);
const panel = ref<HTMLElement | null>(null);
const backdrop = ref<HTMLElement | null>(null);
const controls = ref<HTMLElement | null>(null);
/** Close / prev / next sit outside the panel when the side gutters fit them. */
const outside = ref(false);
const index = ref(0);
const closing = ref(false);
const count = computed(() => props.shots.length);

const EASE = "cubic-bezier(0.32, 0.72, 0, 1)";
const DURATION = 520;

function go(next: number) {
  index.value = Math.min(Math.max(next, 0), count.value - 1);
}

// --- Geometry ---------------------------------------------------------------
type Box = { left: number; top: number; width: number; height: number; radius: string };

const aspect = computed(() => {
  const shot = props.shots[0];
  return shot ? shot.width / shot.height : 16 / 10;
});

/** Centred target box: 80% of the viewport wide (md+), capped by the height. */
function targetBox(): Box {
  const vw = window.innerWidth;
  const vh = window.innerHeight;
  const wide = vw >= 768;
  const pad = wide ? 8 : 4;
  const maxW = wide ? vw * 0.8 : vw - 24;
  const maxH = vh - (wide ? 112 : 96);
  let w = maxW - pad * 2;
  let h = w / aspect.value;
  if (h > maxH - pad * 2) {
    h = maxH - pad * 2;
    w = h * aspect.value;
  }
  const width = w + pad * 2;
  const height = h + pad * 2;
  return { left: (vw - width) / 2, top: (vh - height) / 2, width, height, radius: wide ? "28px" : "18px" };
}

function originBox(): Box | null {
  const el = props.origin;
  if (!el) return null;
  const r = el.getBoundingClientRect();
  if (!r.width) return null;
  return { left: r.left, top: r.top, width: r.width, height: r.height, radius: getComputedStyle(el).borderRadius };
}

const toFrame = (b: Box) => ({
  left: `${b.left}px`,
  top: `${b.top}px`,
  width: `${b.width}px`,
  height: `${b.height}px`,
  borderRadius: b.radius,
});

// Button (40) + gap to the panel (40) + gap to the viewport edge (16).
const OUTSIDE_GUTTER = 96;

function applyBox(b: Box) {
  if (panel.value) Object.assign(panel.value.style, toFrame(b));
  if (controls.value) Object.assign(controls.value.style, toFrame(b));
  outside.value = window.innerWidth >= 768 && b.left >= OUTSIDE_GUTTER;
}

const reduceMotion = () => window.matchMedia("(prefers-reduced-motion: reduce)").matches;

// --- Scroll lock (padding keeps the page from shifting under the card) -----
function lockScroll(on: boolean) {
  const html = document.documentElement;
  if (on) {
    const gap = window.innerWidth - html.clientWidth;
    html.style.overflow = "hidden";
    if (gap > 0) html.style.paddingRight = `${gap}px`;
  } else {
    html.style.removeProperty("overflow");
    html.style.removeProperty("padding-right");
  }
}

// --- Open / close -------------------------------------------------------------
function fade(el: Element | null | undefined, from: number, to: number, opts: KeyframeAnimationOptions) {
  return el?.animate([{ opacity: from }, { opacity: to }], { fill: "both", ...opts });
}

async function show() {
  index.value = Math.min(props.start ?? 0, Math.max(count.value - 1, 0));
  closing.value = false;
  const from = originBox();
  await nextTick();
  if (!dialog.value || !panel.value) return;
  const to = targetBox();
  applyBox(to);
  lockScroll(true);
  dialog.value.showModal();

  const quick = reduceMotion() || !from;
  fade(backdrop.value, 0, 1, { duration: quick ? 200 : 400, easing: "ease-out" });
  if (quick) {
    fade(panel.value, 0, 1, { duration: 200, easing: "ease-out" });
  } else {
    panel.value.animate([toFrame(from), toFrame(to)], { duration: DURATION, easing: EASE });
    // A copy of the card grows with the panel and fades out to reveal the screenshot.
    const g = mountGhost(from);
    g?.animate([{ transform: "scale(1, 1)" }, { transform: ghostScale(from, to) }], { duration: DURATION, easing: EASE, fill: "both" });
    fade(g, 1, 0, { duration: 260, delay: 80, easing: "ease-out" });
  }
  for (const el of dialog.value.querySelectorAll(".home-work-viewer__chrome"))
    fade(el, 0, 1, { duration: 220, delay: quick ? 0 : DURATION - 160, easing: "ease-out" });
}

async function hide() {
  if (closing.value || !dialog.value || !panel.value) return;
  closing.value = true;
  const to = originBox();
  const quick = reduceMotion() || !to;
  const current = targetBox();

  for (const el of dialog.value.querySelectorAll(".home-work-viewer__chrome"))
    fade(el, 1, 0, { duration: 120, easing: "ease-in" });
  fade(backdrop.value, 1, 0, { duration: quick ? 180 : DURATION - 80, easing: "ease-in-out" });

  let animation: Animation | undefined;
  if (quick) {
    animation = fade(panel.value, 1, 0, { duration: 180, easing: "ease-in" });
  } else {
    const duration = DURATION - 60;
    animation = panel.value.animate([toFrame(current), toFrame(to!)], { duration, easing: EASE, fill: "both" });
    // A fresh copy of the card (its current slide) fades in as the panel shrinks,
    // so the panel lands as an exact match of the card underneath.
    const g = mountGhost(to!);
    g?.animate([{ transform: ghostScale(to!, current) }, { transform: "scale(1, 1)" }], { duration, easing: EASE, fill: "both" });
    fade(g, 0, 1, { duration: 240, delay: duration - 320, easing: "ease-out" });
  }

  await animation?.finished.catch(() => {});
  dialog.value?.close();
  lockScroll(false);
  closing.value = false;
  ghost = null;
  open.value = false;
}

// --- Ghost: a clone of the card's bezel, laid out at the card's size and
// scaled with the panel (scale = panel size / card size, so it tracks exactly).
let ghost: HTMLElement | null = null;

function mountGhost(box: Box): HTMLElement | null {
  ghost?.remove();
  ghost = null;
  if (!props.origin || !panel.value) return null;
  const g = props.origin.cloneNode(true) as HTMLElement;
  g.classList.add("home-work-viewer__ghost");
  g.setAttribute("aria-hidden", "true");
  g.inert = true;
  g.removeAttribute("href");
  // Inline so it wins over the card's own .home-work-card__link layout.
  Object.assign(g.style, {
    position: "absolute",
    top: "0",
    left: "0",
    margin: "0",
    width: `${box.width}px`,
    height: `${box.height}px`,
  });
  panel.value.appendChild(g);
  ghost = g;
  return g;
}

const ghostScale = (from: Box, to: Box) => `scale(${to.width / from.width}, ${to.height / from.height})`;

watch(open, (value) => {
  if (value) show();
});

function onResize() {
  if (!open.value || closing.value) return;
  applyBox(targetBox());
  ghost?.remove(); // its scale was for the old size
  ghost = null;
}

onMounted(() => window.addEventListener("resize", onResize));
onBeforeUnmount(() => {
  window.removeEventListener("resize", onResize);
  if (open.value) lockScroll(false);
});

function onCancel(event: Event) {
  event.preventDefault(); // Escape: run the close animation instead.
  hide();
}

function onKeydown(event: KeyboardEvent) {
  if (event.key === "ArrowRight") go(index.value + 1);
  else if (event.key === "ArrowLeft") go(index.value - 1);
}

// --- Swipe -------------------------------------------------------------------
const track = ref<HTMLElement | null>(null);
const dragging = ref(false);
const dragOffset = ref(0);
let startX = 0;
let startTime = 0;
let width = 1;

function onDragStart(event: PointerEvent) {
  if (event.button !== 0 || count.value < 2) return;
  dragging.value = true;
  startX = event.clientX;
  startTime = performance.now();
  width = track.value?.getBoundingClientRect().width || 1;
  (event.currentTarget as HTMLElement).setPointerCapture(event.pointerId);
}

function onDragMove(event: PointerEvent) {
  if (!dragging.value) return;
  let offset = event.clientX - startX;
  const atStart = index.value === 0 && offset > 0;
  const atEnd = index.value === count.value - 1 && offset < 0;
  if (atStart || atEnd) offset *= 0.35;
  dragOffset.value = offset;
}

function onDragEnd() {
  if (!dragging.value) return;
  const offset = dragOffset.value;
  const fast = Math.abs(offset) / Math.max(performance.now() - startTime, 1) > 0.5;
  if (Math.abs(offset) > width * 0.2 || (fast && Math.abs(offset) > 20)) go(index.value + (offset < 0 ? 1 : -1));
  dragOffset.value = 0;
  dragging.value = false;
}

const trackStyle = computed(() => ({
  transform: `translate3d(calc(${-index.value * 100}% + ${dragOffset.value}px), 0, 0)`,
}));

/** Shots far from the card's aspect ratio (e.g. phone screens) are contained, not cropped. */
const fit = (shot: Shot) => (Math.abs(shot.width / shot.height / aspect.value - 1) > 0.15 ? "contain" : "cover");
</script>

<template>
  <Teleport to="body">
    <dialog
      v-if="open"
      ref="dialog"
      class="home-work-viewer"
      :aria-label="`${title} screenshots`"
      :style="{ '--work-gradient': gradient }"
      @cancel="onCancel"
      @keydown="onKeydown"
    >
      <div ref="backdrop" class="home-work-viewer__backdrop" @click="hide" />

      <div ref="panel" class="home-work-viewer__panel">
        <div class="home-work-viewer__frame">
          <div aria-hidden="true" class="home-work-viewer__bg" />
          <div
            :class="['home-work-viewer__stage', { 'home-work-viewer__stage--dragging': dragging }]"
            @pointerdown="onDragStart"
            @pointermove="onDragMove"
            @pointerup="onDragEnd"
            @pointercancel="onDragEnd"
          >
            <div ref="track" class="home-work-viewer__track" :style="trackStyle">
              <img
                v-for="(shot, i) in shots"
                :key="shot.src"
                :src="shot.src"
                :alt="shot.alt"
                :width="shot.width"
                :height="shot.height"
                :aria-hidden="i !== index"
                draggable="false"
                decoding="async"
                :class="['home-work-viewer__img', `home-work-viewer__img--${fit(shot)}`]"
              />
            </div>
          </div>

          <div v-if="count > 1" class="home-work-viewer__pager home-work-viewer__chrome">
            <button
              v-for="(shot, i) in shots"
              :key="shot.src"
              type="button"
              :aria-label="`Show screenshot ${i + 1} of ${count}`"
              :aria-current="i === index"
              :class="['home-work-viewer__dot', { 'home-work-viewer__dot--active': i === index }]"
              @click="go(i)"
              />
          </div>
        </div>
      </div>

      <!-- Not clipped by the panel, so the buttons can sit beside it. -->
      <div ref="controls" :class="['home-work-viewer__controls', { 'home-work-viewer__controls--outside': outside }]">
        <button
          type="button"
          class="home-work-viewer__btn home-work-viewer__btn--close home-work-viewer__chrome"
          aria-label="Close fullscreen"
          @click="hide"
        >
          <IconXLucide class="home-work-viewer__icon" aria-hidden="true" />
        </button>

        <template v-if="count > 1">
          <button
            type="button"
            class="home-work-viewer__btn home-work-viewer__btn--prev home-work-viewer__chrome"
            aria-label="Previous screenshot"
            :disabled="index === 0"
            @click="go(index - 1)"
          >
            <svg class="home-work-viewer__icon home-work-viewer__icon--arrow" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
              <path class="home-work-viewer__shaft" d="M3 12h14" />
              <path class="home-work-viewer__head" d="m9 18-6-6 6-6" />
            </svg>
          </button>
          <button
            type="button"
            class="home-work-viewer__btn home-work-viewer__btn--next home-work-viewer__chrome"
            aria-label="Next screenshot"
            :disabled="index === count - 1"
            @click="go(index + 1)"
          >
            <svg class="home-work-viewer__icon home-work-viewer__icon--arrow" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
              <path class="home-work-viewer__shaft" d="M21 12H7" />
              <path class="home-work-viewer__head" d="m15 18 6-6-6-6" />
            </svg>
          </button>
        </template>
      </div>
    </dialog>
  </Teleport>
</template>

<style lang="scss">
@use "abstracts" as *;

.home-work-viewer {
  position: fixed;
  inset: 0;
  width: 100vw;
  max-width: none;
  height: 100vh;
  height: 100dvh;
  max-height: none;
  margin: 0;
  padding: 0;
  overflow: hidden;
  background: transparent;
  border: 0;

  &::backdrop {
    background: transparent;
  }

  &__backdrop {
    position: absolute;
    inset: 0;
    background-color: rgb(8 8 10 / 0.55);
    backdrop-filter: blur(14px) saturate(120%);

    @include dark {
      background-color: rgb(0 0 0 / 0.65);
    }
  }

  // Same bezel as the card (.home-work-card__link); position/size set from JS.
  &__panel {
    position: fixed;
    padding: 4px;
    overflow: hidden;
    border-radius: 18px;
    background-image: linear-gradient(to bottom in oklab, #fff, #f1f1f4);
    box-shadow:
      inset 0 1px 0 #fff,
      0 0 0 1px #00000012,
      0 40px 100px -20px #000000a6;

    @include mq(md) {
      padding: 8px;
    }

    @include dark {
      background-image: linear-gradient(to bottom in oklab, #2a2a2e, #1b1b1e);
      box-shadow:
        inset 0 1px 0 #ffffff29,
        0 0 0 1px #ffffff12,
        0 40px 100px -20px #000000e6;
    }
  }

  // Same box as the panel (set from JS) but not clipped; only the buttons take clicks.
  &__controls {
    position: fixed;
    z-index: 1;
    pointer-events: none;

    > * {
      pointer-events: auto;
    }
  }

  // Clone of the card (see mountGhost); sits over the panel while it morphs.
  &__ghost {
    z-index: 3;
    pointer-events: none;
    transform-origin: 0 0;
  }

  &__frame {
    position: relative;
    width: 100%;
    height: 100%;
    overflow: hidden;
    border-radius: 14px;
    box-shadow: 0 0 0 1px #00000024;

    @include mq(md) {
      border-radius: 20px;
    }
  }

  &__bg {
    position: absolute;
    inset: 0;
    background: var(--work-gradient, #0d0d0f);
  }

  &__stage {
    position: relative;
    width: 100%;
    height: 100%;
    overflow: hidden;
    cursor: grab;
    touch-action: pan-y pinch-zoom;
    user-select: none;
    background-color: #0d0d0f;

    &--dragging {
      cursor: grabbing;
    }
  }

  &__track {
    display: flex;
    height: 100%;
    transition: transform 0.5s cubic-bezier(0.22, 1, 0.36, 1);

    .home-work-viewer__stage--dragging & {
      transition: none;
    }

    @include reduced-motion {
      transition: none;
    }
  }

  &__img {
    flex: 0 0 100%;
    width: 100%;
    height: 100%;
    pointer-events: none;

    &--cover {
      object-fit: cover;
      object-position: left top;
    }

    &--contain {
      object-fit: contain;
    }
  }

  // Icon-only buttons; a soft shadow keeps them readable over screenshots.
  &__btn {
    position: absolute;
    z-index: 2;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    width: 40px;
    height: 40px;
    color: #fff;
    cursor: pointer;
    border-radius: 999px;
    opacity: 0.75;
    filter: drop-shadow(0 1px 3px rgb(0 0 0 / 0.5));
    transition:
      opacity var(--duration-default) var(--ease-default),
      scale var(--duration-default) var(--ease-default);
    @include focus-ring;

    @include hover {
      opacity: 1;
    }

    &:active {
      scale: 0.92;
    }

    // Dimmed via colour, not opacity, so it still fades with the controls.
    &:disabled {
      color: rgb(255 255 255 / 0.3);
      pointer-events: none;
    }

    // Inside: clear of the bezel (4 / 8px padding).
    &--close {
      top: 8px;
      right: 8px;

      @include mq(md) {
        top: 16px;
        right: 16px;
      }
    }

    // Side arrows on hover-capable screens; touch screens swipe.
    &--prev,
    &--next {
      top: 50%;
      translate: 0 -50%;

      @media (hover: none) {
        display: none;
      }
    }

    &--prev {
      left: 16px;
    }

    &--next {
      right: 16px;
    }

    // Outside: in the gutters beside the panel.
    .home-work-viewer__controls--outside & {
      &--close {
        top: 0;
        right: auto;
        left: calc(100% + 40px);
      }

      &--prev {
        right: calc(100% + 40px);
        left: auto;
      }

      &--next {
        right: auto;
        left: calc(100% + 40px);
      }
    }
  }

  &__icon {
    width: 24px;
    height: 24px;

    @include mq(md) {
      width: 28px;
      height: 28px;
    }
  }

  // Chevron at rest; on hover the line draws in behind it to make an arrow.
  &__head,
  &__shaft {
    transition:
      translate 0.3s var(--ease-default),
      scale 0.3s var(--ease-default),
      opacity 0.2s var(--ease-default);
    transform-box: fill-box;
  }

  &__shaft {
    opacity: 0;
    scale: 0 1;

    // Draws from the tail towards the head.
    .home-work-viewer__btn--prev & {
      transform-origin: right center;
    }

    .home-work-viewer__btn--next & {
      transform-origin: left center;
    }
  }

  &__head {
    .home-work-viewer__btn--prev & {
      translate: 4px 0;
    }

    .home-work-viewer__btn--next & {
      translate: -4px 0;
    }
  }

  @media (hover: hover) {
    .home-work-viewer__btn:hover .home-work-viewer__shaft {
      opacity: 1;
      scale: 1 1;
    }

    .home-work-viewer__btn:hover .home-work-viewer__head {
      translate: 0 0;
    }
  }

  &__pager {
    position: absolute;
    bottom: 12px;
    left: 50%;
    z-index: 2;
    display: flex;
    gap: 6px;
    padding: 6px 8px;
    translate: -50% 0;
    border-radius: 999px;
    background-color: rgb(13 13 15 / 0.45);
    backdrop-filter: blur(8px);

    @include mq(md) {
      bottom: 16px;
    }
  }

  &__dot {
    width: 6px;
    height: 6px;
    cursor: pointer;
    border-radius: 999px;
    background-color: rgb(255 255 255 / 0.45);
    transition:
      width 0.3s var(--ease-default),
      background-color 0.3s var(--ease-default);
    @include focus-ring;

    &--active {
      width: 18px;
      background-color: #fff;
    }
  }
}
</style>
