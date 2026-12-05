<script>
	import copy from "$data/story.json";
	import data from "$data/name_distributions.csv"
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
	// import { isMobile, initMobileWatcher } from "$utils/isMobile.js";

	/*** DIMENSIONS ***/
	let svgHeight = $state(0)
	let containerWidth = $state(0);
	let containerHeight = $state(0);
	let margin = { top: 20, right: 24, bottom: 30, left: 24 };
	let width = $derived(containerWidth - margin.left - margin.right);
	let height = $derived(containerHeight - margin.top - margin.bottom);
	
	const auto_values = data.map(d=> d.auto_retail_service)
	const maxX = Math.max(...Object.values(auto_values));
	const minX = Math.min(...Object.values(auto_values));

	/*** DATA ***/
	let histogramSpecs = histogram()
		.value(d=>d.auto_retail_service)
		.domain([minX,maxX])
		.thresholds(20)
	let bins = $derived(histogramSpecs(data))

	let xAxis;
	let xScale = $derived(scaleLinear()
      .domain([0, maxX])    
      .range([0, width]));

	const yScale = $derived(scaleLinear()
      .domain([0, 200])
      .range([height - margin.bottom, margin.top]));


	$effect(() => {
		// Draw axis
		if (containerWidth > 0 && xAxis) {
			select(xAxis)
			.call(axisBottom(xScale)
			.tickValues([minX,maxX])
		);

		// Append g and draw bars
		let histogramSVG = select("#histogram svg")
		console.log('HISTOGRAM SVG: ', histogramSVG)
		histogramSVG.selectAll("g.histogram-bars").remove();

		histogramSVG.append("g")
			.attr("class", "histogram-bars")
			.attr("fill", "none")
			.attr("stroke", "black")
			.selectAll("rect")
			.data(bins)
			.join("rect")
			.attr("x", d => xScale(d.x0))
			.attr("width", d => xScale(d.x1) - xScale(d.x0))
			.attr("y", d => yScale(d.length))
			.attr("height", d => yScale(0) - yScale(d.length))
			.attr("transform", `translate(${margin.left}, ${0})`)
		}
	});

</script>

<div class="outer-container">
	<div class="chart-container1" bind:clientWidth={containerWidth} bind:clientHeight={containerHeight}>
		<Histogram containerHeight={containerHeight} containerWidth={containerWidth} histogramData={data} label="auto_retail_service" ></Histogram>
	</div>
	<div class="chart-container1" bind:clientWidth={containerWidth} bind:clientHeight={containerHeight}>
		<Histogram containerHeight={containerHeight} containerWidth={containerWidth} histogramData={data} label="nail_salon" ></Histogram>
	</div>
	<div class="chart-container1" bind:clientWidth={containerWidth} bind:clientHeight={containerHeight}>
		<Histogram containerHeight={containerHeight} containerWidth={containerWidth} histogramData={data} label="bakery" ></Histogram>
	</div>
	<div class="chart-container1" bind:clientWidth={containerWidth} bind:clientHeight={containerHeight}>
		<Histogram containerHeight={containerHeight} containerWidth={containerWidth} histogramData={data} label="pizzeria" ></Histogram>
	</div>
	<div class="chart-container1" bind:clientWidth={containerWidth} bind:clientHeight={containerHeight}>
		<Histogram containerHeight={containerHeight} containerWidth={containerWidth} histogramData={data} label="hair_salon" ></Histogram>
	</div>
	<div class="chart-container1" bind:clientWidth={containerWidth} bind:clientHeight={containerHeight}>
		<Histogram containerHeight={containerHeight} containerWidth={containerWidth} histogramData={data} label="restaurant" ></Histogram>
	</div>
	<div class="chart-container1" bind:clientWidth={containerWidth} bind:clientHeight={containerHeight}>
		<Histogram containerHeight={containerHeight} containerWidth={containerWidth} histogramData={data} label="home_improvement" ></Histogram>
	</div>
	<div class="chart-container1" bind:clientWidth={containerWidth} bind:clientHeight={containerHeight}>
		<Histogram containerHeight={containerHeight} containerWidth={containerWidth} histogramData={data} label="bar" ></Histogram>
	</div>
	<div class="chart-container1" bind:clientWidth={containerWidth} bind:clientHeight={containerHeight}>
		<Histogram containerHeight={containerHeight} containerWidth={containerWidth} histogramData={data} label="clothing" ></Histogram>
	</div>
	<div class="chart-container1" bind:clientWidth={containerWidth} bind:clientHeight={containerHeight}>
		<Histogram containerHeight={containerHeight} containerWidth={containerWidth} histogramData={data} label="grocery" ></Histogram>
	</div>
	<!-- <div id="histogram" class="chart-container1" bind:clientWidth={containerWidth} bind:clientHeight={containerHeight}>
		<svg {width} {height} >
			<g
				transform="translate({margin.left}, {height - margin.bottom})"
				opacity=1
				class="x-axis" bind:this={xAxis}
			></g>
		</svg>
	</div> -->
	<div class="transparent-placeholder"></div>
</div>

<style>
	.chart-container1 {
		width: 40vw;
		height: 25vh;
	}
	.outer-container {
		background-color: #fef9f6;
		position: relative;
		width: 100%;
		align-items: center;
		display: flex;
		flex-direction: column;
		padding: 8%;
	}
	/* :global(text) {
		font-family: "Atlas Grotesk";
		font-size: large;
		font-weight: 600;
	} */
	
	


</style>
