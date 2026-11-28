<!--
  Sort toggle next to the tag chips on /projects: "Featured" (the curated
  order in data/projects.ts) or "Newest" (launch month, newest first).
-->
<script setup lang="ts">
type ProjectSortOrder = "featured" | "newest";

const model = defineModel<ProjectSortOrder>({ default: "featured" });

const options: { value: ProjectSortOrder; label: string }[] = [
  { value: "featured", label: "Featured" },
  { value: "newest", label: "Newest" },
];
</script>

<template>
  <div class="project-sort" role="group" aria-label="Sort projects">
    <span class="project-sort__label" aria-hidden="true">Sort</span>
    <div class="project-sort__options">
      <button
        v-for="option in options"
        :key="option.value"
        type="button"
        :aria-pressed="model === option.value"
        :class="['project-sort__option', { 'project-sort__option--active': model === option.value }]"
        @click="model = option.value"
      >
        {{ option.label }}
      </button>
    </div>
  </div>
</template>

<style lang="scss">
@use "abstracts" as *;

.project-sort {
  display: inline-flex;
  flex-shrink: 0;
  align-items: center;
  gap: 6px;
  font-family: var(--font-geist-mono);
  font-size: 11px;
  letter-spacing: 0.22px;
  text-transform: uppercase;

  @include mq(sm) {
    font-size: 12px;
    letter-spacing: 0.24px;
  }

  &__label {
    color: color-mix(in oklab, var(--color-muted-foreground) 60%, transparent);
  }

  &__options {
    display: inline-flex;
    align-items: center;
    gap: 10px;
  }

  &__option {
    position: relative;
    padding: 2px 4px;
    border-radius: calc(var(--radius) - 2px);
    cursor: pointer;
    font: inherit;
    letter-spacing: inherit;
    text-transform: inherit;
    color: color-mix(in oklab, var(--color-muted-foreground) 70%, transparent);
    transition: color 0.2s var(--ease-default);
    @include focus-ring;

    @include hover {
      color: var(--color-foreground);
    }

    & + &::before {
      content: "/";
      position: absolute;
      left: -8.5px;
      color: color-mix(in oklab, var(--color-muted-foreground) 40%, transparent);
      pointer-events: none;
    }

    &--active,
    &--active:hover {
      color: var(--color-foreground);
    }
  }
}
</style>
