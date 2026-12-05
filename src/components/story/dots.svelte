```svelte
<script>
	import data from "$data/name_breakdowns.csv";
	import {
		scaleLinear,
		forceSimulation,
		forceX,
		forceY,
		forceCollide,
		select
	} from "d3";

	/*** DIMENSIONS ***/
	let containerWidth = $state(0);
	let containerHeight = $state(0);

	let width = $derived(containerWidth * 0.8);
	let height = $derived(containerHeight * 0.9);

	let positions_x = $derived({
		technicians: width * 0.3,
		food: width * 0.7,
		beauty: width * 0.18,
		clothingretail: width * 0.5,
		care: width * 0.82
	});

	let positions_y = $derived({
		food: height * 0.295,
		technicians: height * 0.295,
		beauty: height * 0.8,
		care: height * 0.8,
		clothingretail: height * 0.8
	});

	/*** DATA ***/
	let dotPositions = $derived.by(() => {
		if (width <= 0 || height <= 0) {
			return [];
		}

		let dataPoints = [];

		data.forEach((d) => {
			const index_keys = Object.keys(d).filter((key) =>
				key.includes("index")
			);

			index_keys.forEach((key) => {
				if (d[key] > 1) {
					const category = key.split("_")[0];

					dataPoints.push({
						name: d.name,
						gender: d.gender,
						max_index_category: category,
						x: positions_x[category],
						y: positions_y[category],
						radius: Math.sqrt(d.total) * 0.3
					});
				}
			});
		});

		console.log("datapoints:", dataPoints.length);

		// Force simulation to spread dots within their category.
		const forceScale = scaleLinear()
			.domain([0, 30])
			.range([0.0005, 1])
			.clamp(true);

		const sim = forceSimulation(dataPoints)
			.force(
				"x",
				forceX((d) => positions_x[d.max_index_category])
					.strength((d) => forceScale(d.radius))
			)
			.force(
				"y",
				forceY((d) => positions_y[d.max_index_category])
					.strength((d) => forceScale(d.radius))
			)
			.force(
				"collide",
				forceCollide((d) => d.radius + 1.5)
					.iterations(1)
			)
			.alphaDecay(0.02)
			.stop();

		// Fewer ticks makes the initial render much faster.
		for (let i = 0; i < 400; i++) {
			sim.tick();
		}

		return dataPoints;
	});

	$effect(() => {
		if (width > 0 && height > 0) {
			const dotsSvg = select(".dots svg");

			dotsSvg
				.selectAll("circle")
				.data(dotPositions)
				.join("circle")
				.attr(
					"class",
					(d) =>
						`${d.max_index_category} ${
							Math.random() < 0.3 ? "accent" : ""
						}`
				)
				.attr("stroke-width", 1)
				.attr("cx", (d) => d.x)
				.attr("cy", (d) => d.y)
				.attr("r", (d) => d.radius)
				.on("mouseover", function (event, d) {
					const dot = select(this);

					dot.classed("hover", true);

					dotsSvg
						.selectAll("circle")
						.classed("hidden", (d2) => d2.name != d.name);

					const readout = select("#readout");

					readout
						.attr(
							"transform",
							`translate(${d.x + d.radius}, ${d.y - d.radius})`
						)
						.style("fill", "white")
						.raise()
						.style("opacity", 1);

					readout
						.select("rect")
						.attr("width", d.name.length * 16)
						.style("fill", "white");

					readout
						.select("text")
						.text(d.name)
						.attr("fill", "black");
				})
				.on("mouseout", function () {
					const dot = select(this);

					dot.classed("hover", false);

					const readout = select("#readout");
					readout.style("opacity", 0);

					dotsSvg
						.selectAll("circle")
						.classed("hidden", false);
				});
		}
	});
</script>

<div
	class="dots"
	bind:clientHeight={containerHeight}
	bind:clientWidth={containerWidth}
>
	{#if width > 0 && height > 0}
		<svg {width} {height}>
			<g id="readout" opacity="0">
				<rect height="30"></rect>
				<text x="10" y="20"></text>
			</g>
		</svg>
	{/if}
</div>

<style>
	:global(circle) {
		fill-opacity: 1;
		stroke-width: 0.5;
		filter: drop-shadow(
			0.5px 0.5px 0.5px rgba(0, 0, 0, 0.3)
		);
	}

	:global(#readout rect) {
		rx: 0.25%;
		ry: 0.25%;
		stroke-width: 1px;
		stroke: black;
	}

	:global(.technicians) {
		fill: #0091d0;
		stroke: #000000;
	}

	:global(.hover) {
		stroke-width: 2;
	}

	:global(.hidden) {
		opacity: 0.05;
	}

	:global(.technicians.accent) {
		fill: #00aaf3;
	}

	:global(.food) {
		fill: #fa353a;
		stroke: rgb(0, 0, 0);
	}

	:global(.food.accent) {
		fill: #d72a2b;
	}

	:global(.beauty) {
		fill: #ffc507;
		stroke: black;
	}

	:global(.beauty.accent) {
		fill: #fbd866;
	}

	:global(.clothingretail) {
		fill: #64b492;
		stroke: black;
	}

	:global(.clothingretail.accent) {
		fill: #9bdfce;
	}

	:global(.care) {
		fill: #d27e9e;
		stroke: #000000;
	}

	:global(.care.accent) {
		fill: #faa3d9;
	}

	.dots {
		height: 100vh;
		width: 100vw;
		display: flex;
		flex-direction: row;
		align-items: center;
		justify-content: center;
	}

	svg {
		width: 80%;
	}
</style>
