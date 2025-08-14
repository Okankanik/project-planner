<template>
  <nav class="filter-nav">
    <button @click="updateFilter('all')" :class="{ active: current === 'al'}">
      View All
    </button>
    <button
      @click="updateFilter('completed')"
      :class="{ active: current === 'completed'}"
    >
      completed
    </button>
    <button
      @click="updateFilter('ongoing')"
      :class="{ active: current === 'ongoing'}"
    >
      Ongoing
    </button>
  </nav>
</template>

<script>
export default {
  props: ["current"],
  methods: {
    updateFilter(by) {
      this.$emit("filterChange", by);
    },
  },
};
</script>

<style scoped>
.filter-nav {
  display: flex;
  justify-content: center;
  gap: 12px;
  margin: 20px 0;
}

.filter-nav button {
  padding: 8px 16px;
  background: white;
  border: 2px solid #00ce88;
  border-radius: 20px;
  font-size: 14px;
  color: #00ce88;
  cursor: pointer;
  transition: all 0.2s ease;
}

.filter-nav button:hover {
  background: #00ce88;
  color: white;
}

.filter-nav button.selected {
  background: #00ce88;
  color: white;
}
.filter-nav button.active{
  color: grey;
}
</style>
