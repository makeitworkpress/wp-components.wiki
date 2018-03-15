Each atom has unique properties, besides the [common properties](https://github.com/makeitworkpress/wp-components/wiki/Common-Properties) you may give to each atom or molecule. These are listed here. These properties also have default values.

A set of properties is defined while rendering an atom in the following way:

The second parameter are the properties for the given atom. Properties are always in the form of an array,

```php
MakeitWorkPress\WP_Components\Build::atom( 'image', ['lazyload' => true] );
```

## Archive Title
The archive title automatically displays a title if it is used within a post, category or taxonomy archive. Often, this is in the archive.php, category.php or taxonomy.php theme template file.

| Property | Type | Description| Default Values |
| ------------- |:-------------:|:-------------:| -----:|
| custom | string | A custom title | '' |
| types | array | The default titles for different kind of archives | See below |

### Default values for types property
```php
    [
        'author'    => __( 'Posts Author Archive: %s', 'components' ),
        'category'  => single_cat_title( '', false ),
        'day'       => sprintf( __( 'Daily Archives: %s', 'components' ), '<span>' . get_the_date() . '</span>' ),
        'default'   => isset(get_queried_object()->labels->name) ? get_queried_object()->labels->name : __( 'Blog Archives', 'components' ),
        'month'     => sprintf( __( 'Monthly Archives: %s', 'components' ), '<span>' . get_the_date('F Y') . '</span>' ),
        'search'    => sprintf( 
            _n( '%1$s result for: %2$s', '%1$s results for: %2$s', $wp_query->found_posts, 'components' ),
            '<span>' . number_format_i18n( $wp_query->found_posts ) . '</span>',
            '<span>' . get_search_query() . '</span>'
        ),  
        'tag'       => sprintf( __( 'Posts tagged: %s', 'mt' ) , '<span>' . single_tag_title( '', false ) . '</span>' ),
        'tax'       => single_term_title( '', false ),
        'year'      => sprintf( __( 'Yearly Archives: <span>%s</span>', 'mt' ), get_the_date('Y') ),    
    ]
```

## Author

## Breadcrumbs

## Button

## Callback

## Cart

## Comments

## Content

## Copyright

## Date

## Description

## Image

## Logo

## Menu

## Meta

## Modal

## Pagination

## Rate

## Scroll

## Search

## Share

## Sidebar

## Social

## String

## Tabs

## Termlist

## Terms

## Title

## Type

## Video