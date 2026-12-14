<script setup lang="ts">
defineProps<{ title: string; meta?: string; icon?: string }>();
</script>

<template>
  <header class="page-header">
    <div class="page-heading">
      <h1 class="page-title">{{ title }}</h1>
      <p v-if="meta" class="page-meta">{{ meta }}</p>
    </div>
    <div v-if="$slots.actions" class="page-actions"><slot name="actions" /></div>
  </header>
</template>

<style scoped>
.page-header {
  display: flex;
  flex-wrap: wrap;
  align-items: flex-end;
  justify-content: space-between;
  gap: var(--space-3);
  margin-bottom: var(--space-5);
}

.page-heading {
  display: grid;
  gap: 4px;
  min-width: 0;
}

.page-title {
  font-family: var(--font-display);
  font-size: var(--text-xl);
  font-weight: 700;
  letter-spacing: -0.022em;
}

.page-meta {
  color: var(--text-2);
  font-size: var(--text-lg);
}

.page-actions {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: var(--space-2);
}

@media (max-width: 800px) {
  .page-header {
    align-items: flex-start;
  }

  .page-title {
    font-size: 20px;
  }
}
</style>