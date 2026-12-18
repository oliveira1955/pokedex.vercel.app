<template>
  <div class="type-labels">
    <span v-for="type in types" :key="type" class="type-label" :data-type="type">
      <q-icon :name="icons[type]" />{{ typeLabel(type) }}
    </span>
  </div>
</template>

<script setup>
import {
  matEnergySavingsLeaf, matLocalFireDepartment, matWaterDrop, matAcUnit, matAir,
  matBolt, matAutoAwesome, matVisibility, matLandscape, matTerrain,
  matAdjust, matSportsMma, matPestControl, matDarkMode, matSettings,
  matBlurOn, matScience, matWhatshot,
} from "@quasar/extras/material-icons";
import { typeLabel } from "../lib/i18n";
defineProps({ types: { type: Array, required: true } });
const icons = {
  grass: matEnergySavingsLeaf, fire: matLocalFireDepartment, water: matWaterDrop, ice: matAcUnit,
  flying: matAir, electric: matBolt, fairy: matAutoAwesome, psychic: matVisibility,
  ground: matLandscape, rock: matTerrain, normal: matAdjust, fighting: matSportsMma,
  bug: matPestControl, dark: matDarkMode, steel: matSettings, ghost: matBlurOn,
  poison: matScience, dragon: matWhatshot,
};
</script>
