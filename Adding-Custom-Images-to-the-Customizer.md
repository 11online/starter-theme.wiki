You may need to add new custom images to the theme. These could be for more homepage sections with background images or a special sidebar widget with an image. It is easy to add these sections following the steps below.

Open lib/customize.php and add a snippet like the one below under options:

```
'home-widget-1-image' => array(
     'label'         => __( 'Home Widget 1 Section Image:', CHILD_THEME_NAME ),
     'type'          => 'image',
),
```

You will just need to change the label and `home-widget-1-image` to use a unique id.

Then to get it to display as a background image, go to lib/output.php and add a snippet like this:

```
$css .= '.home-widget-1 { background: url(' . get_theme_mod( 'home-widget-1-image', null) . ')}';
```

Again, you'll need to change `home-widget-1-image` to match your id and `.home-widget-1-image` to match the element you want to add the background class to.

If you want to just use it as a regular image, you would do something like this:

```
<img src='<?php get_theme_mod( 'home-widget-1-image', null) ?>'/>
```

or 

```
echo "<img src='" . get_theme_mod( 'home-widget-1-image', null) . '"/>
```