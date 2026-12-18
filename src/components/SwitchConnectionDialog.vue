<script setup lang="ts">
import { ref, onMounted } from 'vue';
import BaseDialog from './dialogs/BaseDialog.vue';
import { t } from '../i18n';

defineProps<{
  current: string;
  next: string;
  /// Transfers still running, cancelled by the disconnection.
  transfers: number;
  /// Files open for editing, no longer sent back once disconnected.
  edits: number;
}>();

const emit = defineEmits<{
  switch: [];
  keep: [];
}>();

const keepRef = ref<HTMLButtonElement | null>(null);

onMounted(() => {
  // Focus the safe choice so Enter does not close the session by accident.
  keepRef.value?.focus();
});
</script>

<template>
  <BaseDialog :title="t.connection.switchTitle" :width="480" @cancel="emit('keep')">
    <p>{{ t.connection.switchText(current, next) }}</p>
    <p v-if="transfers > 0" class="warning">{{ t.connection.switchTransfers(transfers) }}</p>
    <p v-if="edits > 0" class="warning">{{ t.connection.switchEdits(edits) }}</p>
    <template #footer>
      <button ref="keepRef" class="btn" @click="emit('keep')">{{ t.connection.switchKeep }}</button>
      <button class="btn btn-primary" @click="emit('switch')">{{ t.connection.switchConfirm }}</button>
    </template>
  </BaseDialog>
</template>

<style scoped>
.warning {
  color: var(--color-danger);
}
</style>
