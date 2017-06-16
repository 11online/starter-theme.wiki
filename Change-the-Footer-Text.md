# Change the Footer Text

The footer text is changed in functions.php in the following snippet:

```
//* Change the footer text
add_filter('genesis_footer_creds_text', 'sp_footer_creds_filter');
function sp_footer_creds_filter($creds)
{
    $creds = 'Copyright '.date('Y').' -  BY 11online';

    return $creds;
}
```