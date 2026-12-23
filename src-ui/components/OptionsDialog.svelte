<script lang="ts">
  import { onMount } from "svelte";
  import { checkSmtpPort, getCheckUpdates, getSmtpConfig, setCheckUpdates, setSmtpConfig, type SmtpHost } from "../api";
  import { checkUpdate } from "../update.svelte";
  import ConfirmDialog from "./ConfirmDialog.svelte";
  import Icon from "./Icon.svelte";
  import Modal from "./Modal.svelte";
  import ModalFooter from "./ModalFooter.svelte";
  import Select from "./Select.svelte";

  let { onclose }: { onclose: () => void } = $props();

  // Number input: bind:value gives null while the field is empty
  let port = $state<number | null>(null);
  let saved = $state<number | null>(null);
  let host = $state<SmtpHost>("127.0.0.1");
  let savedHost = $state<SmtpHost>("127.0.0.1");
  let confirmExpose = $state(false);
  const HOSTS: { value: SmtpHost; label: string }[] = [
    { value: "127.0.0.1", label: "127.0.0.1 (this machine)" },
    { value: "0.0.0.0", label: "0.0.0.0 (all interfaces)" },
  ];
  let checkUpdates = $state(true);
  let savedCheckUpdates = true;
  let error = $state("");
  let saving = $state(false);
  onMount(() => {
    getCheckUpdates().then((v) => (checkUpdates = savedCheckUpdates = v), () => {});
    getSmtpConfig().then(
      (c) => {
        port = saved = c.port;
        host = savedHost = c.host;
      },
      (e) => (error = String(e)),
    );
  });

  const invalid = $derived(port !== null && !(Number.isInteger(port) && port >= 1 && port <= 65535) ? "Port must be a number between 1 and 65535" : null);

  // Availability of the typed port, checked 300ms after the last keystroke; null while unknown
  let availability = $state<{ state: "current" | "free" | "busy" | "error"; message?: string } | null>(null);
  $effect(() => {
    const p = port;
    const h = host;
    availability = null;
    if (p === null || invalid !== null) return;
    const timer = setTimeout(() => {
      checkSmtpPort(h, p).then(
        (state) => port === p && (availability = { state }),
        (e) => port === p && (availability = { state: "error", message: String(e) }),
      );
    }, 300);
    return () => clearTimeout(timer);
  });
  const DOTS = {
    current: { color: "bg-accent", tip: "Trapped is listening on this port" },
    free: { color: "bg-ok", tip: "Port is available" },
    busy: { color: "bg-danger", tip: "Port is already in use by another program" },
    error: { color: "bg-danger", tip: "Port cannot be used" },
  };
  const dot = $derived(availability ? { ...DOTS[availability.state], tip: availability.message ?? DOTS[availability.state].tip } : { color: "bg-dim", tip: "Checking port" });
  // A busy port only blocks saving when it is a new choice: the other options stay editable while Trapped cannot listen
  const changed = $derived(port !== saved || host !== savedHost);
  const busy = $derived(changed && (availability?.state === "busy" || availability?.state === "error"));

  // Laravel .env snippet: follows the port being typed while it is valid, else the saved one
  const env = $derived(`MAIL_MAILER=smtp
MAIL_HOST=${host === "0.0.0.0" ? "<this machine's IP>" : "127.0.0.1"}
MAIL_PORT=${invalid === null && port !== null ? port : (saved ?? "")}
MAIL_USERNAME=Inbox-Name
MAIL_PASSWORD=null
MAIL_ENCRYPTION=null`);
  let copied = $state(false);
  let copiedTimer: ReturnType<typeof setTimeout> | undefined;
  async function copyEnv() {
    await navigator.clipboard.writeText(env);
    copied = true;
    clearTimeout(copiedTimer);
    copiedTimer = setTimeout(() => (copied = false), 1500);
  }

  function submit(e: SubmitEvent) {
    e.preventDefault();
    // Only when opening to the network, not on every save while it is already open
    if (host === "0.0.0.0" && savedHost !== host) confirmExpose = true;
    else save();
  }

  async function save() {
    confirmExpose = false;
    if (invalid !== null || port === null) return;
    saving = true;
    error = "";
    try {
      if (changed) await setSmtpConfig(host, port);
      if (checkUpdates !== savedCheckUpdates) {
        await setCheckUpdates(checkUpdates);
        if (checkUpdates) checkUpdate();
      }
      onclose();
    } catch (err) {
      error = String(err);
    } finally {
      saving = false;
    }
  }
</script>

<Modal title="Options" class="w-200" {onclose}>
  <form class="form" onsubmit={submit}>
    <!-- One row per option (title + description, control on the right), rows separated by a border -->
    <div>
      <label class="option">
        <span class="text"><strong>SMTP port</strong><span>Port Trapped listens on. Default 2525.</span></span>
        <!-- Availability dot: blue = Trapped's current port, green = free, red = in use or refused, grey = not checked yet -->
        <span class="flex items-center gap-2">
          <span class="size-2 shrink-0 rounded-full {dot.color}" data-tip={dot.tip} role="img" aria-label={dot.tip}></span>
          <!-- svelte-ignore a11y_autofocus -->
          <input class="field w-28 text-right" type="number" min="1" max="65535" autocomplete="off" bind:value={port} autofocus oninput={() => (error = "")} />
        </span>
      </label>
      {#if invalid || error}<p class="error selectable">{invalid || error}</p>{/if}
      <div class="option">
        <span class="text">
          <strong>Listen address</strong>
          <span>All interfaces lets other machines on the network send mail to Trapped. Windows may ask to allow it through the firewall.</span>
        </span>
        <div class="w-60 shrink-0"><Select label="Listen address" bind:value={() => host, (v) => ((host = v), (error = ""))} options={HOSTS} /></div>
      </div>
      <label class="option">
        <span class="text"><strong>Check for updates automatically</strong><span>Looks for a new Trapped version each time the app starts.</span></span>
        <span class="chk"><input type="checkbox" bind:checked={checkUpdates} /><span class="box"><svg viewBox="0 0 16 16"><path d="M3 8.5l3.2 3L13 4.5" /></svg></span></span>
      </label>
    </div>
    <!-- Setup help -->
    <div class="help space-y-2">
      <p>Use the inbox name as the SMTP username, mails sent with it land in that inbox.<br />Trapped creates the inbox on the first mail it receives.</p>
      <p>Laravel <code>.env</code>:</p>
      <div class="relative">
        <pre class="selectable">{env}</pre>
        <button type="button" class="btn bare icon copy" data-tip={copied ? "Copied" : "Copy"} aria-label="Copy configuration" onclick={copyEnv}><Icon name={copied ? "check" : "copy"} /></button>
      </div>
    </div>
    <ModalFooter>
      <button type="button" class="btn ghost" onclick={onclose}>Cancel</button>
      <button type="submit" class="btn" disabled={saving || invalid !== null || port === null || busy}>Save</button>
    </ModalFooter>
  </form>
</Modal>

{#if confirmExpose}
  <ConfirmDialog
    title="Listen on All Interfaces"
    message="Any machine that can reach this one will be able to send mail to Trapped, without a password or encryption."
    note="Only do this on a network you trust."
    confirmLabel="Allow"
    onconfirm={save}
    oncancel={() => (confirmExpose = false)}
  />
{/if}

<style>
  .option {
    display: flex;
    align-items: flex-end;
    gap: calc(var(--spacing) * 6);
    padding: calc(var(--spacing) * 3.5) 0;
  }
  .option:not(:first-child) {
    border-top: 1px solid var(--line);
  }
  /* The modal body padding and the form gap already space the first and last rows */
  .option:first-child {
    padding-top: 0;
  }
  .option:last-child {
    padding-bottom: 0;
  }
  .text {
    flex: 1;
    display: flex;
    flex-direction: column;
    gap: var(--spacing);
  }
  .text strong {
    font-weight: 600;
  }
  .text span {
    color: var(--muted);
  }
  /* No spin buttons on the number field */
  input::-webkit-inner-spin-button,
  input::-webkit-outer-spin-button {
    appearance: none;
    margin: 0;
  }
  input {
    appearance: textfield;
  }
  .help {
    padding-top: calc(var(--spacing) * 4);
    border-top: 1px solid var(--line);
    color: var(--muted);
  }
  .help code,
  .help pre {
    font-family: var(--font-mono);
    color: var(--text);
    background: var(--field);
    border: 1px solid var(--line);
    border-radius: var(--radius-sm);
  }
  .help code {
    padding: 0 var(--spacing);
  }
  .help pre {
    margin: 0;
    padding: calc(var(--spacing) * 3) calc(var(--spacing) * 4);
    line-height: 1.6;
  }
  .copy {
    position: absolute;
    top: calc(var(--spacing) * 1.5);
    right: calc(var(--spacing) * 1.5);
  }
</style>
