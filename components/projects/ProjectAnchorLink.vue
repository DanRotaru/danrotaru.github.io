<!--
  Small "#" at the top-right of a project title: jumps to that project
  (`#project-<slug>`) and copies the deep link to the clipboard.
-->
<script setup lang="ts">
const props = defineProps<{ slug: string; title: string }>();

const hash = computed(() => `#project-${props.slug}`);

function copy() {
  // Let the native hash navigation happen; just copy the resulting URL alongside it.
  const url = `${window.location.origin}${window.location.pathname}${hash.value}`;
  navigator.clipboard?.writeText(url).catch(() => {
    /* clipboard unavailable */
  });
}
</script>

<template>
  <a :href="hash" class="project-anchor" :aria-label="`Link to ${title} (copies URL)`" title="Copy link" @click="copy">
    <IconHashBold aria-hidden="true" class="project-anchor__icon" />
  </a>
</template>

<style lang="scss">
@use "abstracts" as *;

.project-anchor {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 20px;
  height: 20px;
  border-radius: calc(var(--radius) - 2px);
  color: color-mix(in oklab, var(--color-muted-foreground) 50%, transparent);
  transition:
    color 0.2s var(--ease-default),
    background-color 0.2s var(--ease-default);
  @include focus-ring;

  @include hover {
    color: var(--color-foreground);
    background-color: color-mix(in oklab, var(--color-foreground) 6%, transparent);
  }

  &__icon {
    width: 12px;
    height: 12px;
  }
}
</style>
