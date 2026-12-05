<script>
	import copy from "$data/story.json";
	import data from "$data/name_distributions.csv"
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

	let { containerHeight, containerWidth, histogramData, label }  = $props();
	$inspect(label)
	/*** DIMENSIONS ***/
	let margin = { top: 20, right: 24, bottom: 20, left: 24 };
	let width = $derived(containerWidth - margin.left - margin.right);
	let height = $derived(containerHeight - margin.top - margin.bottom);
	
	const category_values = $derived(histogramData.map(d=> d[label]))
	const maxX = $derived(Math.max(...Object.values(category_values)));
	const minX = $derived(Math.min(...Object.values(category_values)));

	/*** DATA ***/
	let histogramSpecs = $derived(histogram()
		.value(d=>d[label])
		.domain([minX,maxX])
		.thresholds(20))
	let bins = $derived(histogramSpecs(histogramData))


	let xAxis;
	let xScale = $derived(scaleLinear()
      .domain([0, maxX])    
      .range([0, width]));

	const yScale = $derived(scaleLinear()
      .domain([0, 300])
      .range([height - margin.bottom, margin.top]));

	$effect(() => {
		// Draw axis
		if (containerWidth > 0 && xAxis) {
			select(xAxis)
			.call(axisBottom(xScale)
			.tickValues([minX,maxX])
		);

		// Append g and draw bars
		let histogramSVG = select(`#${label} svg`)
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
	<div id={label} class="histogram">
		<p>{label}</p>
		<svg {width} {height} >
			<g
				transform="translate({margin.left}, {height-margin.bottom})"
				opacity=1
				class="x-axis" bind:this={xAxis}
			></g>
		</svg>
	</div>

<style>
	
	.histogram {
		border: 1px solid green;
	}
	svg {
		border: 2px solid blue;
	}
	p { 
		position: absolute
	}
</style>
