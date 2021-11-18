### Week 1

**Maandag 8 november**

Als eerste theorieles van het nieuwe vak; frontend-data, hebben we uitleg gekregen over het gebruik van SVG. De opdracht wat om een beetje te leren werken met SVG in html en hoe je het bijv kan stylen etc. 
```html
// html
<svg width="100" height="100">
        <circle cx="50" cy="50" r="40"/>
</svg>

// css
svg:first-of-type circle {
    fill: #a2a2a2
}

svg:first-of-type :hover {
    animation-name: anim;
    animation-duration: 1s;
}
```

Vervolgens heb ik mijn repository aangemaakt, een wiki opgezet en wat algemene environment setup. Ook heb ik nog NPM opgezet om d3 te gebruiken in de komende dagen. Maar later kwam ik erachter dat ik ook gewoon het volgende script kan gebruiken. Wat mij een hoop verwarring, en extra gedoe bespaart omdat ik niet echt te maken heb met het gebruiken van d3 op de server side, en het tonen van de data op de client side.

```html
<script src="https://d3js.org/d3.v7.min.js"></script>
```

***

**Dinsdag 9 november**

Vannochtend kregen we als theorie een korte introductie over D3, waar het voor dient, en hoe voorbeelden van de vele verschillende grafieken er uitzien.
Als 1e opdracht kregen we een linkje naar de [documentatie](https://observablehq.com/collection/@d3/learn-d3) van Mike Bostock (de maker van D3), hier heb ik globaal doorheen gelezen, maar vond het vrij taai en lastig te begrijpen.

Daarna kregen we de opdracht om een [tutorial van Samuel Gratzl](https://www.sgratzl.com/d3tutorial/) voor een bar chart in D3 te doorlopen, en vervolgens de data die in de tutorial gebruikt wordt te vervangen door de data van de api waar we verder mee willen werken. De api die ik gebruik is [tvmaze API](https://api.tvmaze.com), en bevat allerlei data over tv-series, deze data gebruik ik om van een serie (in dit geval Breaking Bad) alle afleveringen en de rating van die afleveringen te tonen.

```js
function update(new_data) {
    xscale.domain([0, d3.max(new_data, (d) => d.rating.average)]);
    yscale.domain(new_data.map((d) => d.name));
    g_xaxis.transition().call(xaxis);
    g_yaxis.transition().call(yaxis);

    const rect = g.selectAll('rect').data(new_data, (d) => d.name).join(

        (enter) => {
            const rect_enter = enter.append('rect').attr('x', 0);
            rect_enter.append('title');
            return rect_enter;
        },

        (update) => update,

        (exit) => exit.remove()
    );

    rect.transition()
        .attr('height', yscale.bandwidth())
        .attr('width', (d) => xscale(d.rating.average))
        .attr('y', (d) => yscale(d.name));

    rect.select('title').text((d) => d.rating.average);
}

```



***

**Woensdag 10 november**

Vandaag kregen we eerst een college van Vincent over het gebruik van scales in D3. Daarna ben ik gaan kijken wat voor andere soort graphs gemaakt kunnen worden, en of deze nuttig zijn voor het idee wat ik uit wil werken. Ik kwam al gauw uit op een pie/donut chart, en besloot een [tutorial](https://www.d3-graph-gallery.com/pie) te volgen. Echter was het probleem dat de tutorials vaak gebruik maken van statische data, en geen data van een API, met als gevolg dat ik de donut chart alleen werkend krijg met statische data. Daar moet ik dus nog mee aan de slag.

```js
let data;

d3.json('https://api.tvmaze.com/shows/30202/episodes')
    .then((json) => {
        data = json;
        update(data);
    });

function update(new_data) {
    const color = d3.scaleOrdinal()
        .range(["#98abc5", "#8a89a6", "#7b6888", "#6b486b"])

    const pie = d3.pie()
        .value(function(d) { return d[1] })
    const data_ready = pie(Object.entries(new_data, (d) => d.rating.average));


    svg
        .selectAll('test')
        .data(data_ready)
        .join('path')
        .attr('d', d3.arc()
            .innerRadius(radius / 2)
            .outerRadius(radius)
        )
        .attr('fill', (d) => { return (color(d.data[1])) })
        .attr("stroke", "white")
        .style("stroke-width", "2px")
        .style("opacity", 1)

}
```

***

**Donderdag 11 november**

Vannochtend hadden we een college van Robert over join(), het enter update en exit principe, en het gebruiken van transities om je visualisatie prettiger te maken om naar te kijken.

Ik ben vervolgens gaan experimenteren met deze transities en het easen van de bars in de bar chart

```js
 rect
        .attr('height', yscale.bandwidth())
        .attr('y', (d) => yscale(d.name))
        .transition()
        .duration(400)
        .ease(d3.easeBackOut.overshoot(1.7))
        .delay((d, i) => {
            return i * 10
        })
        .attr('width', d => xscale(d.rating.average))
```

Ook heb ik nog gebruik gemaakt van scales (om kleuren te genereren in dit geval) zoals Vincent die gisteren heeft besproken.

```js
const color = d3.scaleOrdinal()
    .domain(["a", "b", "c", "d", "e"])
    .range(d3.schemeDark2);

.attr('fill', (d) => { return (color(d.name)) });
```

***

**Vrijdag 12 november**

We kregen vannochtend een college van Suwi die onder andere een demo gaf van hoe je een line chart maakt met D3, door dit voorbeeld realiseerde ik me dat de code die ik nu heb niet echt functional programming is aangezien ik niks echt in functies opsplits. Dus ben ik gaan proberen (met hulp van Suwi's voorbeeld) de code te gaan refactoren door mijn enkele functie update() op te splitsen in createChart() createAxis() createBars() etc.

```js
function createChart(data) {
    const { g_xaxis, g_yaxis } = createAxis(data);
    createBars(data, g_xaxis, g_yaxis, Tooltip);
}

function createAxis(data) {
    const xscale = d3.scaleLinear().range([0, width]);
    const yscale = d3.scaleBand().rangeRound([0, height]).paddingInner(0.15);

    const xaxis = d3.axisTop().scale(xscale);
    const x = g.append('g').attr('class', 'x axis');
    const yaxis = d3.axisLeft().scale(yscale);
    const y = g.append('g').attr('class', 'y axis');

    xscale.domain([0, d3.max(data, (d) => d.rating.average)]);
    yscale.domain(data.map((d) => d.name));
    //render the axis
    x.transition().call(xaxis);
    y.transition().call(yaxis);

    return { x, y, };

}

function createBars(data, x, y) {
    const rect = g.selectAll('rect')
        .data(data, (d) => d.name).join(
            (enter) => {
                const rect_enter = enter
                    .append('rect')
                    .attr('x', 0)
                    .attr('fill', (d) => { return (color(d.name)) });
                rect_enter.append('title');
                return rect_enter;
            },

            (update) => update,

            (exit) => exit.remove()
        );
    rect
        .attr('height', yscale.bandwidth())
        .attr('y', (d) => yscale(d.name))
        .transition()
        .duration(400)
        .ease(d3.easeBackOut.overshoot(1.7))
        .delay((d, i) => {
            return i * 10
        })
        .attr('width', d => xscale(d.rating.average))

    rect.select('title').text((d) => d.rating.average);
}
```

Dit is echter nog niet helemaal gelukt want de bars worden nog niet getekend, ik denk dat er iets mis is met de axis omdat ik deze op een hele andere manier definieër als Suwi in zijn voorbeeld. Ik denk dat ik hem volgende week maar eens ga vragen of hij weet wat er fout is.

***

### Week 2

**Maandag 15 november**

Vandaag hadden we geen les theorieles, dus maakte ik gebruik van de situatie om Suwi te vragen over hoe ik mijn code het beste kan herstructureren en meer gebruik te maken van functional programming. Het probleem bij de poging van vorige week vrijdag was dat ik niet de juiste variabelen returnde , en als argument meegaf aan de functies, en deze dus niet gebruikt konden worden.

```js
function createAxis(data) {
    const xscale = d3.scaleLinear().range([0, width]);
    const yscale = d3.scaleBand().rangeRound([0, height]).paddingInner(0.15);

    const xaxis = d3.axisTop().scale(xscale);
    const g_xaxis = g.append('g').attr('class', 'x axis');
    const yaxis = d3.axisLeft().scale(yscale);
    const g_yaxis = g.append('g').attr('class', 'y axis');

    xscale.domain([0, d3.max(data, (d) => d.rating.average)]);
    yscale.domain(data.map((d) => d.name));

    g_xaxis.transition().call(xaxis);
    g_yaxis.transition().call(yaxis);

    return { g_xaxis, g_yaxis, xscale, yscale };

}

function createBars(data, xscale, yscale) {
    const rect = g.selectAll('rect')
        .data(data, (d) => d.name).join(
            (enter) => {
                const rect_enter = enter
                    .append('rect')
                    .attr('x', 0)
                    .attr('fill', (d) => { return (color(d.name)) });
                rect_enter.append('title');
                return rect_enter;
            },

            (update) => update,

            (exit) => exit.remove()
        );
    rect
        .attr('height', yscale.bandwidth())
        .attr('y', (d) => yscale(d.name))
        .transition()
        .duration(400)
        .ease(d3.easeBackOut.overshoot(1.7))
        .delay((d, i) => {
            return i * 10
        })
        .attr('width', d => xscale(d.rating.average))

    rect.select('title').text((d) => d.rating.average);
}
```

Vervolgens heb ik Suwi nog gevraagd of ik het filteren misschien op een betere manier kan doen (ipv 5x dezelfde check op een checkbox, met een andere filter) 
Suwi heeft me geholpen het dynamisch te maken 

```js
d3.selectAll('#filter').on('change', (e) => {
    const selectedValue = e.target.value;
    const seasonValue = +selectedValue.split('_')[1];
    const filtered_data = data.filter(d => d.season === seasonValue);
    width = 800 - margin.left - margin.right;
    height = 400 - margin.top - margin.bottom;
    createChart(filtered_data)
    cleanUpAxis();
})

//Het verwijderen van de dubbele axis (niet erg netjes)
const cleanUpAxis = () => {
    const oldXAxis = document.getElementsByClassName("x axis")[0];
    const oldYAxis = document.getElementsByClassName("y axis")[0];
    oldXAxis.remove();
    oldYAxis.remove();
}
```

***

**Dinsdag 16 november**

Vandaag ben ik aan de slag gegaan met het maken van een Tooltip element wat data kan laten zien van een bar wanneer er met de cursor over gehovered wordt. Ik heb hiervoor gebruik gemaakt van een van de voorbeelden die Suwi vorige week liet zien.

```js
function createTooltip() {
    d3
        .select("body")
        .append("p")
        .style("opacity", 0)
        .attr("class", "tooltip")
        .style("background-color", "rgb(231, 231, 231)")
        .style("padding", "0.2em")
        .style("position", "absolute");
}

rect
        .on("mouseover", mouseOver)
        .on("mousemove", mouseMove)
        .on("mouseleave", mouseOut)

function mouseOver() {
    d3.select(".tooltip")
        .style("opacity", 1)
};

function mouseOut() {
    d3.select(".tooltip")
        .style("opacity", 0)
}

function mouseMove(d, data) {
    let x = d.clientX;
    let y = d.clientY;
    d3.select(".tooltip")
        .text(data.rating.average)
        .style("left", x + "px")
        .style("top", y + "px")
};
```

***

**Woensdag 17 november**

Ik ben vandaag aan de slag gegaan met het opzetten van mijn documentatie (README en wiki). Verder heb ik kleine aanpassingen gemaakt in de folder structuur van mijn repository, en het selecteren van de kleuren voor de bars met een scale.

```js
const color = d3.scaleOrdinal()
        .domain(data.length.toString())
        .range(["#ffffcc", "#a1dab4", "#41b6c4", "#2c7fb8", "#253494"]);

.append('rect')
                    .attr('fill', (d) => { return (color(d)) });
``` 

Morgen moet ik nog mijn documentatie afmaken, en code comments toevoegen. 

***

**Donderdag 18 november**

Aangezien vandaag om 17:00 de deadline is voor het inleveren van mijn repo, heb ik vandaag veel tijd besteed aan het vullen van mijn wiki.
Verder heb ik code comments toegevoegd om het makkelijker te maken voor anderen om mijn code te begrijpen.
Aan de code zelf is weinig veranderd, dus vandaag geen code snippet :)

***

**Vrijdag 19 november**

👀

***