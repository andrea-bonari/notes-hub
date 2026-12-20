<script lang="ts">
	import './layout.css';
	import favicon from '$lib/assets/favicon.svg';

	let { children } = $props();
</script>

<svelte:head>
	<title>Notes</title>
	<link rel="icon" href={favicon} />
</svelte:head>

<div
	class="relative isolate flex min-h-full flex-col items-center overflow-hidden bg-linear-to-b from-[#1e1e1e] to-[#111111] px-4 py-8 text-white sm:px-6 sm:py-10 lg:py-14"
>
	<div
		aria-hidden="true"
		class="pointer-events-none absolute inset-x-0 top-0 -z-10 h-105 bg-[radial-gradient(60%_100%_at_50%_0%,rgba(56,189,248,0.11),transparent_72%)]"
	></div>
	<div
		aria-hidden="true"
		class="pointer-events-none absolute -top-42.5 left-1/2 -z-10 h-72 w-152 -translate-x-1/2 rounded-full bg-primary-500/10 blur-[120px]"
	></div>
	{@render children()}
</div>
