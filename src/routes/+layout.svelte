<script lang="ts">
	import favicon from '$lib/assets/favicon.svg';
    import Navbar from '$lib/components/Navbar.svelte';

	let { children } = $props();
	import "../app.css";
	import "../index.css";
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>

<!-- insert navbar component -->
<Navbar />
{@render children()}
