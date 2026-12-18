<template>
  <a class="skip" href="#main-content">{{ t("skip") }}</a>
  <header class="topbar">
    <div class="shell topbar-inner">
      <RouterLink class="brand" :to="{ name: 'catalog' }">
        <span class="ball" aria-hidden="true"></span> Pokédex
      </RouterLink>
      <nav :aria-label="t('catalog')">
        <RouterLink v-for="(label, name) in navigation" :key="name" :to="{ name }">
          <DexIcon :name="name" />{{ t(label) }}
          <small v-if="collections[name]?.length">{{ collections[name].length }}</small>
        </RouterLink>
      </nav>
      <div class="preferences">
        <label class="language-select">
          <DexIcon name="language" />{{ locale.toUpperCase() }}<DexIcon name="down" />
          <select v-model="locale" :aria-label="t('language')">
            <option v-for="(label, code) in languages" :key="code" :value="code">{{ label }}</option>
          </select>
        </label>
        <button class="theme-button" type="button" :aria-label="t('darkMode')" :aria-pressed="dark" @click="dark = !dark">
          <DexIcon :name="dark ? 'sun' : 'moon'" />
        </button>
      </div>
    </div>
  </header>
  <main id="main-content" class="shell content" tabindex="-1">
    <IndexPage v-if="catalogView" :key="catalogView" :favorites-view="catalogView === 'favorites'" />
    <RouterView v-if="!catalogView || route.name === 'pokemon'" :key="route.name" />
  </main>
</template>

<script setup>
import { computed, ref, watch } from "vue";
import { useRoute } from "vue-router";
import IndexPage from "./pages/IndexPage.vue";
import { languages, locale, t } from "./lib/i18n";
import { collections } from "./lib/state";

import DexIcon from "./components/DexIcon.vue";
import { readStorage, writeStorage } from "./lib/storage";

const navigation = { catalog: "catalog", favorites: "favorites", comparison: "compare", team: "team" };
const dark = ref(readStorage("pokedex:dark", false));
watch(dark, value => {
  document.documentElement.classList.toggle("dark", value);
  writeStorage("pokedex:dark", value);
}, { immediate: true });

const route = useRoute();
const catalogView = computed(() => {
  if (route.name === "pokemon") return route.query.from === "favorites" ? "favorites" : "catalog";
  return ["catalog", "favorites"].includes(route.name) ? route.name : null;
});
</script>
