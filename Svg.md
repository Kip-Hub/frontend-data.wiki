# SVG

Svg staat voor Scalable Vector Graphic, en is een image format. Het verschil met bijvoorbeeld jpg is dat een SVG zoals de naam al zegt kan schalen zonder in kwaliteit te verminderen. Dit komt omdat SVGs in tegenstelling tot andere  image formats geen gebruik maken van aparte pixels waaruit de afbeelding bestaat, in plaats daarvan bestaat het uit vector data.

```html
// svg element in html
<svg width="100" height="100">
        <circle cx="50" cy="50" r="40"/>
</svg>
```

```css
// stylen van het svg element in css
svg:first-of-type circle {
    fill: #a2a2a2
}
```

### Sources

* https://www.elegantthemes.com/blog/wordpress/what-is-an-svg-file-and-how-do-you-use-it