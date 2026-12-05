<script>
	// import data from "$data/overrepresentation.csv"
    import index from "$data/indices.csv"
    import d from "$data/name_overrepresentation.csv"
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
    
    let { category, image, color } = $props()
    // $inspect(category)
    const colors = {"yellow": "#f5c836", "blue": "#1888ef", "red": "#f72815", "orange":"#f57a1d"}
    const hue = $derived(colors[color])
    // let sortedIndices = index.sort((a, b) => b[category] - a[category]).splice(0,13);
    let sortedIndices = d.sort((a, b) => b[category] - a[category]);
    let data = sortedIndices.splice(0,13)
    /*** DIMENSIONS ***/
	let containerWidth = $state(0);
	let containerHeight = $state(0);
	let margin = { top: 0, right: 0, bottom: 0, left: 0 };
	let width = $derived(containerWidth - margin.left - margin.right);
	let height = $derived((containerHeight - margin.top - margin.bottom));

    const maxWidth = data.reduce((max, d)=> parseFloat(d[category]) > max ? d[category] :max, 0)
    const textEndX = $derived(width * .5)
    const barStartX = $derived(width * .6)

    let xScale = $derived(scaleLinear()
      .domain([0, maxWidth])    
      .range([0, width-barStartX]));

    let yScale = $derived(scaleLinear()
      .domain([0, data.length])    
      .range([0, height]));

    $effect(() => {
        let bars = select(`.svg-bars.${category}`)
        bars.selectAll("g.bar").remove();
        bars.selectAll("g.labels").remove();

        // labels
        bars.append("g")
        .attr("class", "labels")
        .selectAll("text")
        .data(data)
        .join("text")
        .attr("x", textEndX)
        .attr("y", (d, i) => yScale(i) + height/data.length*.66)
        .style("font-size", 17)
        .style("font-weight", "normal")
        .text(d => d.name.toUpperCase())
        .attr("text-anchor", "end")
        .attr("opacity", (d,i) => i==0 ? 1 : .85)
        .style("font-style", "italic")


        // bars
        bars.append("g")
			.attr("class", "bar")
			.attr("fill", hue)
			.attr("stroke", "#fffacc")
            .attr("stroke-width",.5)
			.selectAll("rect")
			.data(data)
			.join("rect")
			.attr("x", barStartX)
			.attr("width", d => xScale(d[category]))
			.attr("y", (d,i) => yScale(i))
            .attr("opacity", (d,i) => i==0 ? 1 : .35)
			.attr("height", d => height/data.length*.66)

      })



</script>

<div class = "chart-container">
    <div class="img-container">
        <img src = "src/data/store_illustrations/{image}.png" alt="store">
    </div>
    <svg class="svg-bars {category}" bind:clientWidth={containerWidth} bind:clientHeight={containerHeight}></svg>
</div>

<style>
.chart-container{
    /* border: 1px solid blue; */
    height: 100%;
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 1%;
}
.img-container {
    flex: 0 0 40%;
    min-height: 0;
    display: flex;
    align-items: center;
    justify-content: center;
    /* border: 1px solid yellow; */
}

.img-container img {
    display: block;
    max-height: 100%; /* contrains image height so doesn't exceed container */
    max-width: 100%;
    object-fit: contain;
}

.svg-bars {
    flex: 1;
    width: 70%;
    /* border: 1px solid purple; */
}
</style>