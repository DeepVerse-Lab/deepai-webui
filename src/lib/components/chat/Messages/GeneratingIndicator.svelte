<script lang="ts">
	import { onMount, onDestroy } from 'svelte';
	export let startedAt: number | undefined = undefined;
	let elapsed = 0;
	let timer: ReturnType<typeof setInterval>;
	const start = startedAt && startedAt > 0 ? startedAt * 1000 : Date.now();
	function tick() { elapsed = Math.max(0, Math.floor((Date.now() - start) / 1000)); }
	onMount(() => { tick(); timer = setInterval(tick, 250); });
	onDestroy(() => clearInterval(timer));
	$: label = elapsed < 60 ? `${elapsed}s` : `${Math.floor(elapsed / 60)}m ${elapsed % 60}s`;
</script>

<div class="flex items-center gap-2.5 py-1" role="status" aria-label="Generating reply">
	<span class="relative flex size-2.5">
		<span class="absolute inline-flex h-full w-full animate-ping rounded-full bg-sky-400 opacity-60"></span>
		<span class="relative inline-flex size-2.5 rounded-full bg-sky-500"></span>
	</span>
	<span class="deepai-shimmer text-[0.90625rem] font-medium">Generating reply</span>
	<span class="flex items-end gap-1" aria-hidden="true">
		<span class="deepai-dot"></span><span class="deepai-dot" style="animation-delay:.15s"></span><span class="deepai-dot" style="animation-delay:.3s"></span>
	</span>
	<span class="rounded-full bg-base-100 px-2 py-0.5 text-xs tabular-nums text-base-500 dark:bg-base-800 dark:text-base-400">{label}</span>
</div>

<style>
	.deepai-dot { width:5px;height:5px;border-radius:9999px;background:#38bdf8;animation:deepai-bounce 1s infinite ease-in-out; }
	.deepai-shimmer { background:linear-gradient(90deg,#64748b 25%,#38bdf8 50%,#64748b 75%);background-size:200% 100%;-webkit-background-clip:text;background-clip:text;color:transparent;animation:deepai-shimmer 1.6s linear infinite; }
	@keyframes deepai-bounce { 0%,100%{transform:translateY(0);opacity:.4} 50%{transform:translateY(-4px);opacity:1} }
	@keyframes deepai-shimmer { to{background-position:-200% 0} }
</style>
