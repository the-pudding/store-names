<script>
	import data from "$data/overrepresentation.csv"
	import Mini from "$components/story/mini.svelte"

	import Histogram from "$components/story/histogram.svelte"
	import {
		scaleLinear,
		range,
		min,
		max,
		groups,
		forceSimulation,
		forceX,
		forceY,
		forceCollide,
		selectAll,
		select,
		axisBottom,
		histogram,
		easeCubicInOut
	} from "d3";
    
    /*** DIMENSIONS ***/
	let { categories, hue }= $props()
	let svgHeight = $state(0)
	let containerWidth = $state(0);
	let containerHeight = $state(0);
	let margin = { top: 20, right: 20, bottom: 20, left: 20 };
	let width = $derived(containerWidth - margin.left - margin.right);
	let height = $derived(containerHeight - margin.top - margin.bottom);


</script>

<div class="outer-container">
	{#each categories as cat, i}	
	<div class = "mini-container" id={i}>
		<Mini category={cat} image={i+1} color={hue}></Mini>
	</div>
	{/each}
</div>

<style>
	.outer-container {
		height: 100vh;
		width: 100vw;
		position: relative;
		padding: 4%;
		background-color: white;
		flex-direction: row;
		justify-content: center;
		display: flex;
		gap: 6px;
	}
	.mini-container {
		margin-left: 10px;
		width: 25vw;
		height: 80vh;
	}

</style>