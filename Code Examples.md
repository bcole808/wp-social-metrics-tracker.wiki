Here are some examples of how to access and display some interesting things with the social data that is now made available in WordPress...

## Display top posts by social score

``` php
// Do a meta query
$args = array(
    'order'			=> 'DESC',
    'orderby'		=> 'meta_value_num',
	'meta_key'		=> 'socialcount_TOTAL',
    'post_status'   => 'publish',
    'post_type'     => 'post'
);

$wp_query = new WP_Query( $args );

// The Loop
if ($wp_query->have_posts()) : while ($wp_query->have_posts()) : 

	$wp_query->the_post(); 

	// DISPLAY POST HERE

endwhile;
endif;
```