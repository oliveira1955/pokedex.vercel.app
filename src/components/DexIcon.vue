<template>
  <svg class="dex-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"
    stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
    <path :d="paths[name]" />
  </svg>
</template>

<script>
const paths = {
  catalog: "M3 4a1 1 0 0 1 1-1h5a1 1 0 0 1 1 1v5a1 1 0 0 1-1 1H4a1 1 0 0 1-1-1z M14 4q0-1 1-1h5q1 0 1 1v5q0 1-1 1h-5q-1 0-1-1z M3 15q0-1 1-1h5q1 0 1 1v5q0 1-1 1H4q-1 0-1-1z M14 15q0-1 1-1h5q1 0 1 1v5q0 1-1 1h-5q-1 0-1-1z",
  list: "M3 5h.5M3 12h.5M3 19h.5M8 5h13M8 12h13M8 19h13",
  favorites: "M12 21 3.8 13C-2 6.9 6.1-.9 12 5.9 17.9-.9 26 6.9 20.2 13Z",
  comparison: "M3 7h17l-4-4m5 14H4l4 4M20 7l-4 4M4 17l4-4",
  team: "M2 20v-1a5 5 0 0 1 5-5h4a5 5 0 0 1 5 5v1M13 7a4 4 0 1 1-8 0 4 4 0 0 1 8 0M17 3.5a4 4 0 0 1 0 7.2M18.5 14.5Q22 15.5 22 20",
  language: "M22 12a10 10 0 1 1-20 0 10 10 0 0 1 20 0M2 12h20M12 2q-8 10 0 20 8-10 0-20",
  down: "m6 9 6 6 6-6",
  moon: "M21 13A9 9 0 0 1 11 3a9.3 9.3 0 1 0 10 10Z",
  sun: "M17 12a5 5 0 1 1-10 0 5 5 0 0 1 10 0M12 2v2m0 16v2M2 12h2m16 0h2M5 5l1.5 1.5m11 11L19 19M5 19l1.5-1.5m11-11L19 5",
  search: "M18 10.5a7.5 7.5 0 1 1-15 0 7.5 7.5 0 0 1 15 0M16 16l5 5",
  random: "M3 6h2c6 0 7 12 13 12h3m-3-3 3 3-3 3M3 18h2q2 0 4-3M15 8q1.4-2 3-2h3m-3-3 3 3-3 3",
  generation: "m12 2 10 5-10 5L2 7Zm-10 10 10 5 10-5M2 17l10 5 10-5",
  type: "M12 2 6.8 10h10.4ZM10 18a4 4 0 1 1-8 0 4 4 0 0 1 8 0M14 14h8v8h-8Z",
  sort: "M3 6h11M3 12h8M3 18h5M18 4v16m-4-4 4 4 4-4",
  up: "M12 21V3m-7 7 7-7 7 7",
  clear: "M6 6l12 12M18 6 6 18",
};
export default {
  props: { name: { type: String, required: true } },
  setup() { return { paths }; },
};
</script>
