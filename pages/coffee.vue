<script setup lang="ts">
import { site } from "@/lib/site";

const WIDGET_URL = "https://buymeacoffee.com/widget/page/danrotaru";

usePageMeta({
  title: `Buy Me a Coffee | Support My Work - ${site.name}`,
  description: "Enjoying the articles, projects or open-source code? Buy me a coffee to support what I build next.",
  path: "/coffee",
  label: "Buy Me a Coffee",
});
</script>

<template>
  <PageHero eyebrow="Support" highlight="a coffee">
    <template #title>
      <IconBmcCup class="coffee-page__title-cup" aria-hidden="true" />Buy me
    </template>
  </PageHero>
  <ContentFrame inner-class-name="coffee-page__body">
    <div class="coffee-page__stage">
      <p class="coffee-page__intro">
        If something here saved you time or taught you something, a coffee keeps the next project going. Thank you!
      </p>

      <div class="coffee-page__widget-wrap">
        <!-- Hand-drawn arrow pointing at the widget from the right (desktop only) -->
        <svg
          class="coffee-page__arrow"
          viewBox="0 0 150 320"
          aria-hidden="true"
        >
          <path
            pathLength="1"
            d="M128 6C92 14 40 60 26 120c-12 52 4 96 42 128 18 15 38 26 64 34"
          />
          <path pathLength="1" class="coffee-page__arrow-head" d="M120 248c6 14 10 26 12 34-14 4-30 4-48 2" />
        </svg>

        <div class="coffee-page__widget">
          <iframe class="coffee-page__frame" :src="WIDGET_URL" title="Buy Me a Coffee" loading="lazy" allow="payment" />
        </div>
      </div>
    </div>
    <p class="coffee-page__fallback">
      Widget not loading?
      <a href="https://buymeacoffee.com/danrotaru" target="_blank" rel="noopener noreferrer">
        Open Buy Me a Coffee
        <IconArrowUpRightSmall class="coffee-page__fallback-icon" aria-hidden="true" />
      </a>
    </p>
    <SupportMethods />
  </ContentFrame>
</template>

<style lang="scss">
@use "abstracts" as *;

.coffee-page {
  &__body {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 32px;
    padding: 48px 20px;
    text-align: center;

    @include mq(md) {
      padding: 64px 40px;
    }
  }

  &__stage {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 24px;
    width: 100%;
  }

  &__title-cup {
    display: inline-block;
    width: auto;
    height: 0.9em;
    margin-right: 0.2em;
    vertical-align: -0.05em;
    color: var(--color-foreground);
  }

  &__widget-wrap {
    position: relative;
    display: flex;
    justify-content: center;
    width: 100%;
  }

  &__arrow {
    display: none;
    position: absolute;
    top: -110px;
    left: calc(50% + 240px + 24px);
    width: 150px;
    height: 320px;
    overflow: visible;
    pointer-events: none;
    /* Path is drawn for the left side; mirror it so it curls in from the right. */
    transform: scaleX(-1);
    color: color-mix(in oklab, var(--color-foreground) 35%, transparent);

    @include mq(lg) {
      display: block;
    }

    path {
      fill: none;
      stroke: currentColor;
      stroke-width: 3;
      stroke-linecap: round;
      stroke-linejoin: round;
      stroke-dasharray: 1;
      stroke-dashoffset: 1;
      animation: coffee-arrow-draw 0.9s ease-out 0.3s forwards;
    }

    .coffee-page__arrow-head {
      animation-delay: 1.1s;
      animation-duration: 0.35s;
    }
  }

  @include reduced-motion {
    &__arrow path {
      animation: none;
      stroke-dashoffset: 0;
    }
  }

  &__intro {
    max-width: 48ch;
    font-size: 16px;
    line-height: 1.5;
    text-wrap: pretty;
    color: color-mix(in oklab, var(--color-foreground) 85%, transparent);
  }

  &__widget {
    width: 100%;
    max-width: 480px;
    overflow: hidden;
    background-color: #fff;
    border: 1px solid var(--color-border);
    border-radius: 16px;
  }

  &__frame {
    display: block;
    width: 100%;
    height: 680px;
    border: 0;
  }

  &__fallback {
    font-size: 14px;
    color: var(--color-muted-foreground);

    a {
      color: var(--color-foreground);
      text-decoration: underline;
      text-underline-offset: 3px;
    }
  }

  &__fallback-icon {
    display: inline-block;
    width: 14px;
    height: 14px;
    margin-left: 2px;
    vertical-align: -1px;
    transition: transform 0.2s ease;

    a:hover & {
      transform: translate(2px, -2px);
    }
  }
}

@keyframes coffee-arrow-draw {
  to {
    stroke-dashoffset: 0;
  }
}
</style>
