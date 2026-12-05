
<script>
	import Scrolly from "$components/helpers/Scrolly.svelte";
	import copy from "$data/story-new.json";
	import data from "$data/industry_by_gender.csv";
	import {
		scaleLinear,
		forceSimulation,
		forceX,
		forceY,
		forceCollide,
		selectAll,
		axisBottom,
	} from "d3";

	/*** SCROLLY ***/
	let value = $state(0);
	let filteredStages = $derived(copy.gender);
	let currentId = $derived(value !== undefined ? value : 0);
	let signpost = $state(1);

	// Once the final step is reached, keep the beeswarm permanently.
	let hasFinished = $state(false);

	$effect(() => {
		if (currentId === filteredStages.length - 1) {
			hasFinished = true;
			signpost = 5;
		} else if (currentId < 2 && !hasFinished) {
			signpost = 1;
		}
	});

	const showGrid = $derived(
		!hasFinished && currentId === 0 && signpost === 1
	);

	/*** DIMENSIONS ***/
	let plotWidth = $state(0);
	let plotHeight = $state(0);

	let margin = {
		top: 20,
		right: 24,
		bottom: 48,
		left: 24
	};

	let width = $derived(plotWidth);
	let height = $derived(plotHeight);

	/*** RESPONSIVE STOREFRONT SIZE ***/
	const cols = 8;
	const rows = Math.ceil(data.length / cols);

	const gridPadding = $derived(width * 0.075);
	const cellWidth = $derived(
		(width - gridPadding * 2) / cols
	);
	const cellHeight = $derived(cellWidth);

	const storeWidth = $derived(cellWidth * 0.98);

	/*** SCALES ***/
	const xScale = $derived(
		scaleLinear()
			.domain([0, 100])
			.range([margin.left, width - margin.right])
	);

	/*** INITIAL GRID POSITIONS ***/
	const gridX = (i) => {
		return (
			gridPadding +
			(i % cols) * cellWidth +
			cellWidth / 2
		);
	};

	const gridY = (i) => {
		return (
			(height - cellHeight * rows) / 2 +
			Math.floor(i / cols) * cellHeight +
			cellHeight / 2
		);
	};

	/*** BEESWARM POSITIONS ***/
	let storePositions = $derived.by(() => {
		if (!width || !height) return [];

		const dataPoints = data.map((d, i) => {
			const percentage = parseFloat(d.pct_female);
			const scaledX = xScale(percentage);

			return {
				category: d.industry,
				grid_x: gridX(i),
				grid_y: gridY(i),
				pct_female: d.pct_female,
				x: scaledX,
				y: height * 0.48,
				size: d.total_names
			};
		});

		const sim = forceSimulation(dataPoints)
			.force("x", forceX((d) => d.x).strength(2))
			.force("y", forceY((d) => d.y).strength(0.1))
			.force("collide", forceCollide(storeWidth * 0.4).iterations(3))
			.alphaDecay(0.02)
			.stop();

		for (let i = 0; i < 300; ++i) {
			sim.tick();
		}

		return dataPoints;
	});

	/*** AXIS ***/
	$effect(() => {
		if (width > 0) {
			selectAll("#beeswarm .x-axis")
				.call(
					axisBottom(xScale)
						.tickValues([0, 25, 50, 75, 100])
						.tickFormat((d) => `${d}/${100 - d}`)
				)
				.selectAll("text")
				.attr("dy", "1em")
				.style("font-size", "14px");
		}
	});

	/*** SCROLL POSITIONS ***/
	const stepPositions = [
		"center", "center", "center", "center",
		"middle-right", "middle-right", "right", "right",
		"right", "right"
	];

	/*** HIGHLIGHTS ***/
	const highlight_key = [
		[],
		[],
		["hair_salon", "barber"],
		["garden_center", "florist"],
		["restaurant"],
		["pizzeria", "bar", "restaurant"],
		["restaurant", "diner", "coffee", "bakery"],
		["furniture_and_home", "antique and vintage"],
		["furniture_and_home", "antique and vintage"],
		[]
	];

	const currentHighlights = $derived(
		highlight_key[currentId] ?? []
	);


/*** HIGHLIGHT COLLISION LAYOUT ***/
const highlightY = $derived.by(() => {
	const positions = storePositions.map((point) => point.y);

	if (!storePositions.length || !currentHighlights.length) {
		return positions;
	}

	const boxSize = storeWidth * 0.9;
	const gap = 50;
	const collisionDistance = boxSize + gap;

	const minY = margin.top + boxSize / 2;
	const maxY = height - margin.bottom - boxSize / 2;

	const searchStep = 2;

	// Keep original indices so the resulting positions map
	// back to storePositions.
	const highlighted = storePositions
		.map((point, index) => ({ point, index }))
		.filter(({ point }) =>
			currentHighlights.includes(point.category)
		)
		.sort((a, b) => a.point.x - b.point.x);

	const n = highlighted.length;

	// Check whether two stores overlap at their given positions.
	const overlaps = (a, b, yA = a.point.y, yB = b.point.y) => {
		const overlapsX =
			Math.abs(a.point.x - b.point.x) < collisionDistance;

		const overlapsY =
			Math.abs(yA - yB) < collisionDistance;

		return overlapsX && overlapsY;
	};

	// Check whether a group can all stay at their original positions.
	const canStay = (group) => {
		for (let i = 0; i < group.length; i++) {
			for (let j = i + 1; j < group.length; j++) {
				if (overlaps(group[i], group[j])) {
					return false;
				}
			}
		}
		return true;
	};

	// The generic restaurant should remain at its original position.
	const fixedIndices = highlighted
		.map((item, i) =>
			item.point.category === "restaurant" ? i : -1
		)
		.filter((i) => i !== -1);

	// Try placing the movable stores around the stores we've decided
	// to keep fixed. Return null if all movable stores cannot be placed.
	const placeMovable = (fixed, movable) => {
		const placed = fixed.map((item) => ({
			item,
			y: item.point.y
		}));

		const result = new Map();

		// Fixed stores retain original positions
		for (const item of fixed) {
			result.set(item.index, item.point.y);
		}

		for (const item of movable) {
			const originalY = item.point.y;
			let chosenY = null;

			// Try the original position, then down, then up
			for (
				let distance = 0;
				distance <= height;
				distance += searchStep
			) {
				const candidates =
					distance === 0
						? [originalY]
						: [
							originalY + distance,
							originalY - distance
						];

				for (const candidateY of candidates) {
					if (
						candidateY < minY ||
						candidateY > maxY
					) {
						continue;
					}

					const candidate = {
						point: item.point
					};

					const collision = placed.some((other) => {
						const overlapsX =
							Math.abs(item.point.x - other.item.point.x) <
							collisionDistance;

						const overlapsY =
							Math.abs(candidateY - other.y) <
							collisionDistance;

						return overlapsX && overlapsY;
					});

					if (!collision) {
						chosenY = candidateY;
						break;
					}
				}

				if (chosenY !== null) break;
			}

			if (chosenY === null) {
				return null;
			}

			result.set(item.index, chosenY);

			placed.push({
				item,
				y: chosenY
			});
		}

		return result;
	};

	// Enumerate possible groups of stores that can stay fixed
	// (start with largest groups to minimize number moved)
	const candidates = [];

	for (let mask = 0; mask < (1 << n); mask++) {
		const group = highlighted.filter((_, i) =>
			mask & (1 << i)
		);

		// generic restaurant fixed
		const includesFixed = fixedIndices.every((i) =>
			group.some((item) => item.index === highlighted[i].index)
		);

		if (!includesFixed) continue;
		if (!canStay(group)) continue;

		candidates.push(group);
	}

	// Largest fixed groups first
	candidates.sort((a, b) => b.length - a.length);

	// Try each possible fixed group until all remaining
	// can be placed without overlap
	for (const fixed of candidates) {
		const fixedSet = new Set(fixed.map((item) => item.index));

		const movable = highlighted.filter(
			(item) => !fixedSet.has(item.index)
		);

		const result = placeMovable(fixed, movable);

		if (result) {
			for (const [index, y] of result) {
				positions[index] = y;
			}

			return positions;
		}
	}

	// Fallback: retain original positions if no valid arrangement
	// found within the plotting bounds.
	return positions;
});

	const displayNames = {
		"child_care": "Child care",
		"butcher_deli": "Deli",
		"ice_cream_candy": "Ice cream shop",
		"books": "Bookstore",
		"liquor_smoke": "Liquor store",
		"bike": "Bike shop",
		"pet": "Pet shop",
		"auto_retail_service": "Mechanic",
		"antique and vintage": "Antique & Vintage",
		"furniture_and_home": "Furniture & Home"
	}

	/*** ILLUSTRATION MAPPING ***/
	const dataNamesToIllustrationNames = {
		"bowling and arcade": "pizza",
		"child_care": "daycare",
		"chinese_restaurant": "chinese",
		"mexican_restaurant": "mexican",
		"tattoo": "tattoo",
		"pizzeria": "pizza",
		"restaurant": "restaurant",
		"pub": "pub",
		"nail_salon": "nail",
		"boutique": "clothing",
		"locksmith": "hardware",
		"pet": "pet",
		"diner": "diner",
		"jewelry": "flower-shop",
		"hair_salon": "hair",
		"sports_bar": "pub",
		"sandwich": "diner",
		"clothes_tailor": "tailor",
		"antique and vintage": "antiques",
		"sporting_goods": "sporting",
		"home_improvement": "plumbing",
		"butcher_deli": "diner",
		"theater": "theater",
		"auto_retail_service": "mechanic",
		"clothing": "clothing",
		"florist": "flower-shop",
		"music": "music",
		"grocery": "grocery",
		"liquor_smoke": "liquor",
		"tech": "tech",
		"furniture_and_home": "furniture",
		"drugstore": "drugstore",
		"ice_cream_candy": "icecream",
		"books": "bookshop",
		"bar": "bar",
		"furniture_home": "furniture",
		"garden_center": "garden",
		"coffee": "coffee",
		"barber": "barber-shop",
		"bakery": "bakery",
		"bike": "bike",
		"car_dealership": "car"
	};
</script>

<div class="outer-container">
	<div class="sticky-container">
		<div id="beeswarm" class="chart-container">
			<div
				class="plot-area"
				bind:clientWidth={plotWidth}
				bind:clientHeight={plotHeight}
			>
				<svg width={width} height={height}>
					<g
						class="axis x-axis"
						transform="translate(0, {height - margin.bottom})"
						opacity={(currentId > 0 || signpost === 5) ? 1 : 0}
					></g>
				</svg>

				<div
					class="axis_labels"
					style:opacity={(currentId > 0 || signpost === 5) ? 1 : 0}
				>
					<div class="male">More male</div>
					<div class="female">More female</div>
				</div>

				<div class="storefronts-overlay">
					<div class="pct-labels">
						{#each storePositions as point}
							<div
								class="label"
								class:highlighted={currentHighlights.includes(point.category)}
								style="left: {point.x}px; top: -5px;"
							>	
								<!-- <p>
									{@html (displayNames[point.category] ?? point.category).replaceAll("_", "<br>")}
								</p>								 -->
								<p>{Number(point.pct_female) > 50 ? Number(point.pct_female).toFixed(1) :  100-Number(point.pct_female).toFixed(1)}%<br>{Number(point.pct_female) > 50 ? "female" : "male" }</p>
							</div>
						{/each}
					</div>

					<svg class="lines" width={width} height={height}>
						{#each storePositions as point}
							<line
								class="line"
								class:highlighted={currentHighlights.includes(point.category)}
								x1={point.x}
								y1={margin.top*3}
								x2={point.x}
								y2={height - margin.bottom}
								stroke-dasharray="10"
								stroke-width="2"
							/>
						{/each}
					</svg>

					{#each storePositions as point, i}
						<div
							class="store"
							class:beeswarm={!showGrid}
							class:static={showGrid}
							class:highlighted={currentHighlights.includes(point.category)}
							class:off={currentId > 1 && currentId < filteredStages.length && !currentHighlights.includes(point.category)}
							style="
								--store-width: {storeWidth}px;
								--offset-y: {showGrid ? 0 : highlightY[i] - point.y}px;
								left: {showGrid ? point.grid_x : point.x}px;
								top: {showGrid ? point.grid_y : point.y}px;
							"
						>
							<img
								class="building"
								src="src/data/uniques_full/{dataNamesToIllustrationNames[point.category] ?? "mechanic"}.png"
								alt="storefront"
							/>
						</div>
					{/each}
				</div>
			</div>
		</div>
	</div>

	<div class="scrolly-outer {stepPositions[currentId]}">
		<Scrolly bind:value>
			{#each filteredStages as text, num}
				<div
					class="step {stepPositions[num]}"
					class:active={num === currentId}
					class:hidden={text.length === 0}
				>
					<p>{@html text}</p>
				</div>
			{/each}
		</Scrolly>
	</div>
</div>

<style>
	.outer-container {
		position: relative;
		width: 100%;
	}

	.sticky-container {
		background-color: white;
		width: 98%;
		height: 100svh;
		position: sticky !important;
		top: 0;
		z-index: 1;
		margin: auto;
	}

	.chart-container {
		width: 100%;
		height: 100%;
		box-sizing: border-box;
		position: relative;
		pointer-events: none;
		background-color: white;
		padding: 16px;
	}

	.plot-area {
		position: absolute;
		inset: 16px;
	}

	.plot-area > svg {
		position: absolute;
		inset: 0;
		display: block;
		overflow: visible;
	}

	.storefronts-overlay {
		position: absolute;
		inset: 0;
		pointer-events: none;
		overflow: visible;
	}

	/* Percentage labels */
	.pct-labels {
		width: 100%;
		height: 100%;
		position: absolute;
		font-family: "Atlas Grotesk";
		font-size: 12px;
		/* font-weight:600 */

	}

	.label {
		position: absolute;
		opacity: 0;
		transform: translateX(-50%);
		text-align: center;
		transition: opacity 300ms ease;
		z-index: 30;
		background-color: white;
	}

	.label.highlighted {
		opacity: 1;
	}

	.label p {
		margin: 0;
		text-transform: capitalize;
	}

	/* Storefront illustrations */
	.store {
		width: var(--store-width);
		position: absolute;
		display: grid;
		grid-template-columns: 1fr;
		grid-template-rows: 1fr;
		place-items: center;

		transform: translate(
			-50%,
			calc(-50% + var(--offset-y, 0px))
		);

		z-index: 8;
		pointer-events: auto;
		cursor: pointer;

		transition:
			left 600ms ease,
			top 600ms ease,
			transform 600ms cubic-bezier(0.22, 1, 0.36, 1),
			opacity 300ms ease;
	}

	.store.beeswarm {
		width: calc(var(--store-width) * 0.72);
	}

	.store .building {
		grid-column: 1;
		grid-row: 1;
		width: 100%;
		height: auto;
		z-index: 2;
		display: block;
		transform: scale(1);
		transition: transform 300ms ease;
	}

	.store.static {
		opacity: 0.9;
	}

	.store.off {
		opacity: 0.05;
	}

	.store.highlighted {
		z-index: 10;
		opacity: 1;
	}

	/* Enlarge on scroll highlight OR hover. */
	.store.beeswarm.highlighted .building,
	.store.beeswarm:hover .building {
		transform: scale(1.9);
	}

	.store.beeswarm:hover {
		z-index: 20;
	}

	.store .window {
		grid-column: 1;
		grid-row: 1;
		z-index: 1;
		width: 80%;
		padding-top: 25%;
	}

	.store.highlighted .window {
		opacity: 1;
	}

	/* Vertical guide lines */
	.lines {
		position: absolute;
		inset: 0;
		overflow: visible;
	}

	.line {
		opacity: 0;
		transition: opacity 300ms ease;
	}

	.line.highlighted {
		opacity: 1;
		stroke: rgb(154, 168, 180);
	}

	/* Axis */
	.axis_labels {
		position: absolute;
		left: 0;
		right: 0;
		bottom: 0;
		display: flex;
		flex-direction: row;
		font-weight: 800;
		font-family: "Atlas Grotesk";
		transition: opacity 300ms ease;
	}

	.male {
		margin-right: 0;
		text-align: left;
		width: 100%;
	}

	.female {
		margin-right: 0;
		text-align: right;
		width: 100%;
	}

	/* Scrollytelling */
	.scrolly-outer {
		display: flex;
		flex-direction: row;
		width: 100%;
		position: relative;
		z-index: 2;
	}

	.scrolly-outer.center {
		justify-content: center;
	}


	.scrolly-outer.right {
		justify-content: flex-end;
	}

	.scrolly-outer.middle-right {
		/* justify-content: flex-end; */
		margin-left: 15%;
		justify-content: center;
	}

	.scrolly-outer.left {
		justify-content: flex-start;
	}

	.step {
		height: auto;
		padding: 5%;
		display: flex;
		box-sizing: content-box;
		opacity: 0;
		margin-bottom: 100vh;
	}

	.step.active {
		opacity: 1;
		background: rgba(255, 255, 255, 0.969);
		align-items: center;
		border: 2px solid black;
	}

	.step.hidden {
		opacity: 0;
	}

	.step.active.center,
	.step.active.middle-right {
		border-radius: 0.25em;
		text-align: center;
	}

	.step.active.right {
		border-radius: 0.25em 0 0 0.25em;
		text-align: right;
	}

	.step.active.left {
		border-radius: 0 0.25em 0.25em 0;
		text-align: left;
	}

	.step p {
		color: rgb(25, 25, 25);
		max-width: 20vw;
		font-size: large;
		font-family: "Atlas Grotesk";

	}

	/* Smaller screens */
	@media (max-width: 700px) {
		.chart-container {
			padding: 10px;
		}

		.plot-area {
			inset: 10px;
		}

		.axis_labels {
			font-size: 11px;
		}

		.step p {
			max-width: 65vw;
			font-size: medium;
		}
	}
</style>
