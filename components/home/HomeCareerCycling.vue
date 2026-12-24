<!-- Home row: "Hobby → Career", bike commute and freelance. -->
<script setup lang="ts">
import { homeCareerPathCards, homeFitnessCards, homeFreelanceCards } from "@/data/home";

const { hobby } = homeCareerPathCards;
const { commute } = homeFitnessCards;
const { orders } = homeFreelanceCards;
const cell = "home-bento-section__cell";
</script>

<template>
  <HomeBentoSection id="career-cycling">
    <div :class="[cell, `${cell}--span-4`]">
      <HomeBentoCard data-card-id="17" :eyebrow="hobby.eyebrow" :title="hobby.title" :href="hobby.href">
        <HomeExpHobbyCareer :shift="hobby" />
      </HomeBentoCard>
    </div>
    <div :class="[cell, `${cell}--span-4`]">
      <HomeBentoCard data-card-id="20" :eyebrow="commute.eyebrow" :title="commute.title">
        <HomeBikeCommute
          :saved="commute.saved"
          :bike-label="commute.bikeLabel"
          :car-label="commute.carLabel"
          :caption="commute.caption"
        />
      </HomeBentoCard>
    </div>
    <div :class="[cell, `${cell}--span-4`, `${cell}--full-md`]">
      <HomeBentoCard data-card-id="28" :eyebrow="orders.eyebrow" :title="orders.title" :href="orders.href">
        <HomeExpOrders :count="orders.count" :caption="orders.caption" />
      </HomeBentoCard>
    </div>
  </HomeBentoSection>
</template>
