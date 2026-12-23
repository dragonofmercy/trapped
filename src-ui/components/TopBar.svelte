<script lang="ts">
  import type { Inbox } from "../api";
  import { retrySmtp, smtp } from "../smtp.svelte";
  import Icon from "./Icon.svelte";
  import Select from "./Select.svelte";

  let { inboxes, currentInboxId, onselect, onmanage, onoptions, onabout }: { inboxes: Inbox[]; currentInboxId: number; onselect: (id: number) => void; onmanage: () => void; onoptions: () => void; onabout: () => void } = $props();

  const options = $derived(inboxes.map((i) => ({ value: i.id, label: i.name, badge: i.count })));

  const status = $derived(smtp.status);

  let retrying = $state(false);
  async function retry() {
    retrying = true;
    await retrySmtp();
    retrying = false;
  }
</script>

{#snippet inboxIcon()}
  <span class="flex text-cyan"><Icon name="inbox" /></span>
{/snippet}

<div class="card flex items-center gap-2 p-3">
  <div class="w-72"><Select label="Inbox" bind:value={() => currentInboxId, (v) => onselect(v)} {options} icon={inboxIcon} /></div>
  <button type="button" class="btn icon" data-tip="Manage inboxes" aria-label="Manage inboxes" onclick={onmanage}><Icon name="mailpen" /></button>

  <div class="ml-auto flex items-center gap-2 me-2">
    {#if status?.listening}
      <span class="size-2 rounded-full bg-ok"></span>
      <span class="font-mono text-muted">{status.address}</span>
    {:else if status}
      <span class="size-2 rounded-full bg-danger"></span>
      <span class="selectable text-danger">{status.error ?? "SMTP server not running"}</span>
      <button type="button" class="btn" disabled={retrying} onclick={retry}><Icon name="reset" />Retry</button>
    {/if}
  </div>
  <button type="button" class="btn icon" data-tip="Options" aria-label="Options" onclick={onoptions}><Icon name="gear" /></button>
  <button type="button" class="btn icon" data-tip="About" aria-label="About" onclick={onabout}><Icon name="info" /></button>
</div>
