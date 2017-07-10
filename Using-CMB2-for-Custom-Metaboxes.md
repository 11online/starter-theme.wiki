If you need custom metaboxes in your theme, follow these steps:

1. Download the code <a href='https://github.com/CMB2/CMB2' target="_blank">here</a>.

2. Create a cmb2 directory in the theme's root directory and place the cmb2 code there. A proper structure would look this this:
```
/starter-theme
  /cmb2
  functions.php
  style.sass
```

3. Add the following code to functions.php:
```
/**
 * Include cmb2
 */
if ( file_exists( __DIR__ . '/cmb2/init.php' ) ) {
  require_once __DIR__ . '/cmb2/init.php';
} elseif ( file_exists(  __DIR__ . '/CMB2/init.php' ) ) {
  require_once __DIR__ . '/CMB2/init.php';
}
```

4. Add your metaboxes to functions.php. Make sure you update the prefix and field ids if you use the sample below:
```
add_action( 'cmb2_admin_init', 'cmb2_sample_metaboxes' );
/**
 * Define the metabox and field configurations.
 */
function cmb2_sample_metaboxes() {

	// Start with an underscore to hide fields from custom fields list
	$prefix = '_yourprefix_';

	/**
	 * Initiate the metabox, this contains the fields you define below
	 */
	$cmb = new_cmb2_box( array(
		'id'            => 'test_metabox',
		'title'         => __( 'Test Metabox', CHILD_THEME_NAME ),
		'object_types'  => array( 'page', ), // Post type
		'context'       => 'normal',
		'priority'      => 'high',
		'show_names'    => true, // Show field names on the left
		// 'cmb_styles' => false, // false to disable the CMB stylesheet
		// 'closed'     => true, // Keep the metabox closed by default
	) );

	// Regular text field
	$cmb->add_field( array(
		'name'       => __( 'Test Text', CHILD_THEME_NAME ),
		'desc'       => __( 'field description (optional)', CHILD_THEME_NAME ),
		'id'         => $prefix . 'text',
		'type'       => 'text',
		'show_on_cb' => 'cmb2_hide_if_no_cats', // function should return a bool value
		// 'sanitization_cb' => 'my_custom_sanitization', // custom sanitization callback parameter
		// 'escape_cb'       => 'my_custom_escaping',  // custom escaping callback parameter
		// 'on_front'        => false, // Optionally designate a field to wp-admin only
		// 'repeatable'      => true,
	) );

	// URL text field
	$cmb->add_field( array(
		'name' => __( 'Website URL', CHILD_THEME_NAME ),
		'desc' => __( 'field description (optional)', CHILD_THEME_NAME ),
		'id'   => $prefix . 'url',
		'type' => 'text_url',
		// 'protocols' => array('http', 'https', 'ftp', 'ftps', 'mailto', 'news', 'irc', 'gopher', 'nntp', 'feed', 'telnet'), // Array of allowed protocols
		// 'repeatable' => true,
	) );

	// Email text field
	$cmb->add_field( array(
		'name' => __( 'Test Text Email', CHILD_THEME_NAME ),
		'desc' => __( 'field description (optional)', CHILD_THEME_NAME ),
		'id'   => $prefix . 'email',
		'type' => 'text_email',
		// 'repeatable' => true,
	) );

	// Add other metaboxes as needed

}
```

View the <a href='https://github.com/CMB2/CMB2/wiki' target="_blank">full CMB2 documentation here</a>.
