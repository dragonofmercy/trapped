<script lang="ts">
  import Modal from "./Modal.svelte";
  import ModalFooter from "./ModalFooter.svelte";

  let { title, message, note = "This action cannot be undone.", confirmLabel, onconfirm, oncancel }: { title: string; message: string; note?: string; confirmLabel: string; onconfirm: () => void; oncancel: () => void } = $props();
</script>

<Modal {title} class="w-110" onclose={oncancel}>
  <div class="space-y-4">
    <div class="space-y-1">
      <p>{message}</p>
      <p class="text-muted">{note}</p>
    </div>
    <ModalFooter>
      <!-- Focus on Cancel: a reflex Enter must not confirm. -->
      <!-- svelte-ignore a11y_autofocus -->
      <button type="button" class="btn ghost" onclick={oncancel} autofocus>Cancel</button>
      <button type="button" class="btn danger" onclick={onconfirm}>{confirmLabel}</button>
    </ModalFooter>
  </div>
</Modal>
