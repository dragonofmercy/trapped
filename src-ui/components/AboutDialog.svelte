<script lang="ts">
  import { getVersion } from "@tauri-apps/api/app";
  import { openUrl } from "@tauri-apps/plugin-opener";
  import logo from "../../src-tauri/icons/128x128.png";
  import Icon from "./Icon.svelte";
  import Modal from "./Modal.svelte";
  import ModalFooter from "./ModalFooter.svelte";

  let { onclose }: { onclose: () => void } = $props();

  const REPOSITORY = "https://github.com/dragonofmercy/trapped";

  let version = $state("");
  let error = $state("");
  getVersion().then(
    (v) => (version = v),
    () => {},
  );

  // Opened in the default browser, never inside the app
  function open(e: MouseEvent & { currentTarget: HTMLAnchorElement }) {
    e.preventDefault();
    openUrl(e.currentTarget.href).catch((err) => (error = String(err)));
  }
</script>

{#snippet link(href: string, label: string)}
  <a {href} onclick={open} class="inline-flex items-center gap-1.5 rounded-sm font-medium text-accent-hi hover:underline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-cyan">{label}<Icon name="external" /></a>
{/snippet}

<Modal title="About" header={false} {onclose}>
  <div class="space-y-4">
    <div class="flex items-center gap-4">
      <img src={logo} alt="" class="size-14" />
      <div>
        <p class="text-base font-bold">Trapped</p>
        <p class="selectable text-muted">Version {version}</p>
      </div>
    </div>
    <p class="text-muted">SMTP mail catcher for Windows. MIT License.</p>
    <div class="flex gap-5">
      {@render link(REPOSITORY, "GitHub")}
      {@render link(`${REPOSITORY}/releases`, "Release notes")}
    </div>
    {#if error}<p class="error selectable">{error}</p>{/if}
    <ModalFooter>
      <!-- Else the first link takes the focus -->
      <!-- svelte-ignore a11y_autofocus -->
      <button type="button" class="btn ghost" onclick={onclose} autofocus>Close</button>
    </ModalFooter>
  </div>
</Modal>
