You can modify the home page widgets markup in `front-page.php` in the `add_home_page_widgets` function.

The default markup is:

```
genesis_widget_area( 'home-widget-1', array(
	'before' => '<div id="home-widget-1" class="home-widget-1 widget-area"><div class="wrap">',
	'after'  => '</div></div>',
) );
```

The `<div class="wrap"></div>` puts the widget content within the `wrap` class, which is the theme's content container so then content isn't full width. 

The markup can be changed to add/modify elements, classes, ids.

If you change the classes and you still want to use the default customizer background images, you'll need to change the class names in `lib/output.php` as well.

```
$css .= '.home-widget-1 { background: url(' . get_option( 'home-widget-1-image', null) . ')}';
```

The theme has default styling for the home page widgets in `sass-partials/_home-widgets.sass`

```
.home-widget-1
	background-size: cover !important
	background-position: center !important
	padding: 300px 0
	text-align: center

.home-widget-2
	background: $backgroundColor
	color: $accentColor
	text-align: center
	padding: 150px 0
	.widget-title
		color: $accentColor

.home-widget-3
	text-align: center
	padding: 150px 0

.home-widget-4
	background-size: cover !important
	background-position: center !important
	padding: 150px 0
	text-align: center

.home-widget-5
	text-align: center
	padding: 150px 0
```