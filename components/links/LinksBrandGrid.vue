<!-- "Brand" — favicon / logo marks previewed at several sizes on light and dark. -->
<script setup lang="ts">
type Tone = "light" | "dark";

// `tone` forces a card background for marks that would vanish on the group's own one.
const ICONS: { file: string; tone?: Tone }[] = [
  { file: "favicon.svg" },
  { file: "favicon-light.svg" },
  { file: "favicon-transparent-white.svg", tone: "dark" },
  { file: "favicon-transparent-dark.svg", tone: "light" },
];

const SIZES = [16, 32, 64, 128] as const;

const GROUPS = [
  { title: "On light", tone: "light" },
  { title: "On dark", tone: "dark" },
] as const;
</script>

<template>
  <div class="links-brand-grid" data-tray="">
    <div v-for="group in GROUPS" :key="group.tone" class="links-brand-grid__group">
      <h3 class="links-brand-grid__heading">{{ group.title }}</h3>
      <div class="links-brand-grid__items">
        <figure
          v-for="icon in ICONS"
          :key="icon.file"
          :class="['links-brand-grid__figure', `links-brand-grid__figure--${icon.tone ?? group.tone}`]"
        >
          <div class="links-brand-grid__sizes">
            <img
              v-for="size in SIZES"
              :key="size"
              :src="`/static/brand/${icon.file}`"
              :width="size"
              :height="size"
              alt=""
              loading="lazy"
            />
          </div>
          <figcaption class="links-brand-grid__caption">{{ icon.file }}</figcaption>
        </figure>
      </div>
    </div>
  </div>
</template>

<style lang="scss">
@use "abstracts" as *;

.links-brand-grid {
  display: flex;
  flex-direction: column;
  gap: 12px;
  padding: 12px;
  @include hatch;

  &__group {
    display: flex;
    flex-direction: column;
    gap: 8px;
  }

  &__heading {
    padding-inline: 4px;
    font-family: var(--font-sans);
    font-size: 10px;
    letter-spacing: 1px;
    text-transform: uppercase;
    color: var(--color-muted-foreground);
  }

  &__items {
    display: grid;
    grid-template-columns: minmax(0, 1fr);
    gap: 12px;

    @include mq(md) {
      grid-template-columns: repeat(2, minmax(0, 1fr));
    }

    @include mq(lg) {
      grid-template-columns: repeat(4, minmax(0, 1fr));
    }
  }

  &__figure {
    margin: 0;
    padding: 16px;
    border-radius: calc(var(--radius) * 1.8);
    box-shadow: 0 0 0 1px var(--color-border);
    background:
      repeating-conic-gradient(#8882 0 25%, transparent 0 50%) 0 0 / 16px 16px,
      #f7f7f8;
    color: #0d0d0f;

    &--dark {
      background:
        repeating-conic-gradient(#8882 0 25%, transparent 0 50%) 0 0 / 16px 16px,
        #1a1025;
      color: #f7f7f8;
    }
  }

  &__sizes {
    display: flex;
    flex-wrap: wrap;
    align-items: flex-end;
    gap: 14px;

    img {
      flex-shrink: 0;
    }
  }

  &__caption {
    margin-top: 10px;
    font-family: ui-monospace, monospace;
    font-size: 14px;
    line-height: 1.4;
    opacity: 0.8;
  }
}
</style>
