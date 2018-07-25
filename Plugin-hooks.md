# Plugin's hooks

Plugin allows to bind the hooks on Word Press manner using [`add_filter()`](https://developer.wordpress.org/reference/functions/add_filter/) function.

### wpcfp_get_post_metadata

```php
/**
 * Filters of retrieved metadata of a post to link rewrite.
 *
 * @since 1.2.0
 *
 * @param array   $post_meta  The metadata returned from get_post_meta.
 * @param WP_Post $post       The post object.
 */
$filtered_post_meta = apply_filters( 'wpcfp_get_post_metadata', $post_meta, $post );
```

Example:
```
$filter = function ($post_meta, $post) {
    return $post_meta; // do dome logic with values
};
add_filter( 'wpcfp_get_post_metadata', $filter, 1, 2 );
```

### wpcfp_get_post_metadata_single

```php
/**
 * Filters of retrieved single metadata of a post to link rewrite.
 *
 * @since 1.4.0
 *
 * @param mixed|null $values      The metadata values returned from get_post_meta.
 * @param string     $field_name  Name of metadata field.
 * @param array      $field_attr  The metadata field rewrite permalink attributes.
 * @param WP_Post    $post        The post object.
 */
$filtered_post_meta = apply_filters( 'wpcfp_get_post_metadata', $post_meta, $post );
```

Example:
```
$filter = function ($post_meta_values, $meta_key, $meta_key_attrs, $post) {
    return $values; // do dome logic with value
};
add_filter( 'wpcfp_get_post_metadata_single', $filter, 1, 4 );
```
