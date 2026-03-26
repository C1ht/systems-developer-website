<script lang="ts">
	import './layout.css';
	import favicon from '$lib/assets/favicon.svg';

	let { children } = $props();
	  import Navbar from '$lib/components/navbar.svelte';
	  	  import Hero from '$lib/components/hero.svelte';
</script>
<Navbar />
<Hero />
<svelte:head><link rel="icon" href={favicon} /></svelte:head>
{@render children()}
