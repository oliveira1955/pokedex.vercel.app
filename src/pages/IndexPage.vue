<template>
  <section class="catalog-intro">
    <div class="landscape" aria-hidden="true"></div>
    <RouterLink v-for="friend in friends" :key="friend.slug" class="scenic-link" :class="friend.slug" :to="profile(friend)">
      <img :src="'/art/' + friend.id + '.png'" :alt="nameOf(friend)">
    </RouterLink>
    <div class="hero-copy">
      <h1 v-if="favorites">{{ t("favorites") }}</h1>
      <h1 v-else>{{ t("heading") }} <span>Pokédex</span></h1>
      <p v-if="!favorites">{{ t("intro") }}</p>
      <div class="search-row">
        <label class="catalog-search">
          <DexIcon name="search" />
          <input ref="search" v-model="list.search" type="search" :aria-label="t('search')" :placeholder="t('search')"
            aria-keyshortcuts="/" @input="resetPosition" @keydown.enter="openFirst">
          <kbd v-if="!list.search" aria-hidden="true">/</kbd>
        </label>
        <button class="random-button" type="button" :disabled="!filtered.length" :aria-label="t('random')" @click="randomPokemon">
          <DexIcon name="random" /><span>{{ t("random") }}</span>
        </button>
      </div>
    </div>
  </section>

  <section class="catalog-filters" :aria-label="t('search')">
    <h2 role="status">Pokémon <span>{{ format(filtered.length) }}</span></h2>
    <div class="filter-options">
      <label class="filter-select">
        <DexIcon name="generation" />
        <span aria-hidden="true">{{ list.generation ? regions[Number(list.generation) - 1] : t('generation') }}</span>
        <select v-model="list.generation" :aria-label="t('generation')" @change="resetPosition">
          <option value="">{{ t("allGenerations") }}</option>
          <option v-for="(region, i) in regions" :key="region" :value="String(i + 1)">{{ region }} · {{ t("generation") }} {{ i + 1 }}</option>
        </select>
        <DexIcon name="down" />
      </label>
      <label class="filter-select">
        <DexIcon name="type" />
        <span aria-hidden="true">{{ list.type ? typeLabel(list.type) : t('type') }}</span>
        <select v-model="list.type" :aria-label="t('type')" @change="resetPosition">
          <option value="">{{ t("allTypes") }}</option>
          <option v-for="type in sortedTypes" :key="type" :value="type">{{ typeLabel(type) }}</option>
        </select>
        <DexIcon name="down" />
      </label>
      <label class="filter-select">
        <DexIcon name="sort" />
        <span aria-hidden="true">{{ t(list.sort) }}</span>
        <select v-model="list.sort" :aria-label="t('sort')" @change="resetPosition">
          <option value="number">{{ t("number") }}</option>
          <option value="name">{{ t("name") }}</option>
        </select>
        <DexIcon name="down" />
      </label>
    </div>
    <label class="retro-switch">
      <span>{{ t("retro") }}</span><span>{{ t("retroShort") }}</span>
      <input v-model="retro.enabled" role="switch" type="checkbox" :aria-label="t('retro')">
    </label>
    <div class="view-switch">
      <button v-for="view in ['grid', 'list']" :key="view" type="button" :aria-pressed="layout === view"
        :aria-label="t(view)" :title="t(view)" @click="layout = view">
        <DexIcon :name="view === 'grid' ? 'catalog' : view" />
      </button>
    </div>
  </section>
  <div v-if="hasFilters" class="active-filters">
    <button type="button" @click="clearFilters"><DexIcon name="clear" />{{ t("clear") }}</button>
  </div>
  <div v-if="!filtered.length" class="notice empty-results">
    <template v-if="favorites && !collections.favorites.length">
      <DexIcon name="favorites" />
      <p>{{ t("noFavorites") }}</p>
      <RouterLink class="button primary" :to="{ name: 'catalog' }">{{ t("catalog") }}</RouterLink>
    </template>
    <p v-else>{{ t("noResults") }}</p>
  </div>

  <div class="catalog-grid" :class="{ 'catalog-list': layout === 'list' }">
    <article v-for="(entry, i) in filtered.slice(0, list.limit)" :style="{ '--delay': (i % 12) * 24 + 'ms' }" :key="entry.slug" class="pokemon-card type-theme" :data-primary-type="entry.types[0]">
      <RouterLink class="card-link" :to="profile(entry)">
        <span class="entry-number">{{ formatNumber(entry.number) }}</span>
        <PokemonArt :pokemon="entry" :name="nameOf(entry)" :retro="retro.enabled" :eager="i < 5" />
        <div class="card-caption">
          <h2>{{ nameOf(entry) }}</h2>
          <TypeLabels :types="entry.types" />
        </div>
      </RouterLink>
      <button class="icon-button card-favorite" type="button" :aria-pressed="isFavorite(entry)"
        :aria-label="(isFavorite(entry) ? t('unfavorite') : t('favorite')) + ' · ' + nameOf(entry)"
        @click="toggle('favorites', entry.slug)">
        <DexIcon name="favorites" />
      </button>
    </article>
  </div>
  <div v-if="filtered.length > list.limit" class="load-more">
    <button class="button primary" type="button" @click="list.limit += 24">{{ t("loadMore") }}</button>
    <small>{{ t("shown") }} {{ format(list.limit) }} / {{ format(filtered.length) }}</small>
  </div>
  <Transition name="reveal">
    <button v-if="showTop" type="button" class="back-top" :aria-label="t('top')" @click="backToTop"><DexIcon name="up" /></button>
  </Transition>
</template>

<script setup>
import { computed, nextTick, onBeforeUnmount, onMounted, ref, watch } from "vue";
import { useRouter } from "vue-router";
import DexIcon from "../components/DexIcon.vue";
import { readStorage, writeStorage } from "../lib/storage";
import PokemonArt from "../components/PokemonArt.vue";
import TypeLabels from "../components/TypeLabels.vue";
import { bySlug, entries, formatNumber, normalize, typeNames } from "../lib/pokemon";
import { format, locale, nameOf, t, typeLabel } from "../lib/i18n";
import { catalogList, collections, favoritesList, retro, toggle } from "../lib/state";

const router = useRouter();
const friends = [bySlug.get("pikachu"), bySlug.get("eevee")];
const search = ref(null);
const showTop = ref(false);
const layout = ref(readStorage("pokedex:layout", "grid"));
watch(layout, value => writeStorage("pokedex:layout", value));
const props = defineProps({ favoritesView: Boolean });
const favorites = computed(() => props.favoritesView);
const list = computed(() => favorites.value ? favoritesList : catalogList);
const regions = ["Kanto", "Johto", "Hoenn", "Sinnoh", "Unova", "Kalos", "Alola", "Galar", "Paldea"];
const sortedTypes = computed(() => [...typeNames].sort((a, b) => typeLabel(a).localeCompare(typeLabel(b), locale.value)));
const isFavorite = entry => collections.favorites.includes(entry.slug);
const hasFilters = computed(() => Boolean(list.value.generation || list.value.type || list.value.search || list.value.sort !== "number"));
const searchIndex = computed(() => new Map(entries.map(entry => [
  entry, [...new Set([entry.slug, ...Object.values(entry.names)])].map(normalize),
])));
const filtered = computed(() => {
  const query = normalize(list.value.search.trim());
  const number = query.match(/^#?\s*(\d+)$/);
  const result = entries.filter(entry =>
    (!list.value.generation || String(entry.generation) === list.value.generation) &&
    (!list.value.type || entry.types.includes(list.value.type)) &&
    (!favorites.value || isFavorite(entry)) &&
    (!query || (number ? entry.number === Number(number[1]) :
      searchIndex.value.get(entry).some(name => name.includes(query)))));
  return list.value.sort === "name" ? result.sort((a, b) => nameOf(a).localeCompare(nameOf(b), locale.value)) : result;
});

function profile(entry) {
  return { name: "pokemon", params: { name: entry.slug }, query: favorites.value ? { from: "favorites" } : {} };
}
function openFirst(event) {
  if (!event.isComposing && filtered.value.length) router.push(profile(filtered.value[0]));
}
function randomPokemon() {
  const index = Math.floor(Math.random() * filtered.value.length);
  router.push(profile(filtered.value[index]));
}
function focusSearch(event) {
  if (event.key !== "/" || event.ctrlKey || event.metaKey || event.altKey ||
    event.target.matches("input, select, textarea") || document.querySelector("dialog[open]")) return;
  event.preventDefault();
  search.value.focus();
}
function checkScroll() { showTop.value = window.scrollY > window.innerHeight; }
function backToTop() {
  const reduce = window.matchMedia("(prefers-reduced-motion: reduce)").matches;
  window.scrollTo({ top: 0, behavior: reduce ? "auto" : "smooth" });
}
function resetPosition() { list.value.limit = 24; list.value.scroll = 0; }
function clearFilters() {
  Object.assign(list.value, { search: "", generation: "", type: "", sort: "number" });
  resetPosition();
}
onBeforeUnmount(() => {
  list.value.scroll = window.scrollY;
  window.removeEventListener("keydown", focusSearch);
  window.removeEventListener("scroll", checkScroll);
});
onMounted(async () => {
  window.addEventListener("keydown", focusSearch);
  window.addEventListener("scroll", checkScroll, { passive: true });
  await nextTick();
  window.scrollTo({ top: list.value.scroll, behavior: "auto" });
});
</script>
