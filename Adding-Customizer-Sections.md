# Adding Customizer Sections

Go to lib/customize.php and add a snippet like the following:

```
$wp_customize->add_section( 'eleven-online-settings', array(
	'title'    => __( 'Custom Images', 'Theme Name' ),
	'priority' => 35,
) );
```

Make sure that `eleven-online-settings` is a unique section. Then when you add new settings and controls, like this:

```
$wp_customize->add_setting( 'home-widget-1-image', array(
	'default'  => sprintf( '', get_stylesheet_directory_uri(), "" ),
	'type'     => 'option',
) );

$wp_customize->add_control( new ElevenOnline_Image_Control( $wp_customize, 'home-widget-1-image', array(
	'label'    => sprintf( __( 'Home Widget 1 Section Image:', 'Theme Name' ), "" ),
	'section'  => 'eleven-online-settings',
	'settings' => 'home-widget-1-image',
	'priority' => 1,
) ) );
```

Make sure the `add_control` section setting corresponds to the section you want to add it to. 