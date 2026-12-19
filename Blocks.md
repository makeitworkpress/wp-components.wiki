All components are available as blocks in the block editor (Gutenberg), next to the [PHP API](https://github.com/makeitworkpress/wp-components/wiki). This chapter explains how the blocks work, the settings that all blocks share and the settings of each block.

## How the blocks work
* Every atom and molecule (except the PHP-only `callback` and `string` atoms) is registered as a dynamic block named `wpc/{component}`, such as `wpc/title` or `wpc/posts`. The blocks are registered automatically when `Boot` is loaded. Use `new Boot(['blocks' => false])` to disable them.
* The blocks are listed in the inserter under **Components: Atoms** and **Components: Molecules**.
* Blocks are rendered on the server with the same templates as the PHP API, so a block and `wpc_atom()` or `wpc_molecule()` with the same properties render the same html. The editor shows a live preview of the block.
* The block settings are the properties of the component. Settings that have a control are found in the block sidebar. All other settings can be added in the code editor (see below).
* Scripts and styles that a block needs (such as Tiny Slider, ScrollReveal or the map scripts) are only loaded on pages that use them.
* Blocks are available since WP Components 2.0 and require WordPress 6.3 or higher.

## Common settings
Every block has the panels below in the block sidebar, for the [common properties](https://github.com/makeitworkpress/wp-components/wiki/Common-Properties).

| Panel | Setting | Values |
| ----- | ------- | ------ |
| Layout | `align` | Default, `left`, `center`, `right` |
| Layout | `display` | Default, `block`, `inline`, `inline-block`, `flex`, `grid`, `none` |
| Layout | `float` | None, `left`, `right` |
| Layout | `position` | Default, `relative`, `absolute`, `fixed`, `sticky` |
| Layout | `grid` | Grid column classes, such as `half` or `third` (the list and section blocks have their own grid setting) |
| Dimensions | `width` | A minimum width with unit, such as `100px`, `50%` or `10rem` |
| Dimensions | `height` | A minimum height with unit, such as `100px`, `50vh` or `10rem` |
| Appearance | `background` | A color, gradient or image url, such as `#ffffff`, `rgb(0,0,0)` or `url(...)` |
| Appearance | `color` | The text color, such as `#000000` or `rgb(0,0,0)` |
| Appearance | `border` | The border color or gradient, such as `#000000` or `linear-gradient(...)` |
| Appearance | `rounded` | None, `small`, `medium`, `large`, `full` |
| Appearance | `boxshadow` | None, `small`, `medium`, `large` |
| Appearance | `overlay` | An overlay preset: `dark`, `light` or custom |
| Animation & Effects | `animation` | None, `fadein`, `fadeindown`, `slideinleft`, `slideinright` and the [animate.css](https://animate.style) animations `bounce`, `flash`, `pulse`, `shake`, `swing`, `tada`, `wobble`, `zoomIn` (requires `animate` in `Boot`) |
| Animation & Effects | `appear` | Appears when scrolling into view (ScrollReveal): None, `bottom`, `left`, `right`, `top` |
| Animation & Effects | `hover` | A [hover.css](https://ianlunn.github.io/Hover/) effect, such as `grow`, `pulse` or `float` (requires `hover` in `Boot`) |
| Animation & Effects | `parallax` | Adds a parallax effect to the background |
| Media | `video` | The url of a background video |

## Settings in the code editor
Settings that are lists or objects (such as the atoms of a section, the items of a list or the query arguments of the posts block) have no control in the sidebar. These can be set in the **Code editor** of the block editor (Options ⋮ › Code editor), as JSON in the comment of the block, with the same structure as the PHP properties:

```html
<!-- wp:wpc/section {"columns":[{"column":"half","atoms":[{"atom":"title","properties":{"title":"Our story","tag":"h2"}}]},{"column":"half","atoms":[{"atom":"button","properties":{"label":"Contact us","link":"/contact/"}}]}]} /-->

<!-- wp:wpc/posts {"view":"grid","query_args":{"posts_per_page":6,"category_name":"news"}} /-->

<!-- wp:wpc/list {"items":[{"title":"Free shipping","icon":"fas fa-truck"},{"title":"Easy returns","icon":"fas fa-undo"}]} /-->
```

Nested components use `{"atom": "name", "properties": {}}` or `{"molecule": "name", "properties": {}}`. Their properties are the settings of that component.

## Context-dependent blocks
Some blocks show data of the current page, post or query, and work best in specific templates (for example in the Site Editor):

| Block | Works in |
| ----- | -------- |
| Archive Title | Archive, search and 404 templates |
| Description | Anywhere with its own text; shows the archive description on archive pages if empty |
| Author, Date | Singular pages and loops of posts only (the posts block, the main loop or the core Query Loop block). Elsewhere these blocks render nothing |
| Content, Termlist, Type, Meta, Rate, Share, Comments | Singular templates or loops, as they use the current post |
| Pagination | Archive templates (main query), or single templates with the `post` type |
| Posts | Anywhere with its own query; with **Inherit Query** in archive and search templates |

Editor previews have no current post or archive, so these blocks may show an empty preview or the latest posts.

## Restrictions in blocks
Block settings are entered by editors, so they are sanitized, while properties passed through PHP are trusted as given:

* All settings are sanitized according to their type. Settings with fixed options (such as html tags) must be one of these options; other values are replaced by the default.
* The html `attributes` only accept `class`, `data`, `dir`, `download`, `href`, `id`, `itemid`, `itemprop`, `itemref`, `itemscope`, `itemtype`, `lang`, `rel`, `role`, `style`, `tabindex`, `target`, `title`, `aria-*` and `data-*`.
* The PHP-only `callback` and `string` atoms are not rendered in blocks, also not when nested in a section, header, footer or slider.
* The posts block can't pass a custom `query`, and its `query_args` are restricted to published posts of public post types (maximum 100 per page). Allowed keys can be changed with the `components_block_query_args` filter.
* The menu block only passes safe `wp_nav_menu()` arguments (no `walker`, `fallback_cb` or `items_wrap`).
* The map `id` must be a valid javascript variable name, the comments `template` must be a php file inside the theme, and the meta block only shows public meta of published posts.

## Filters
| Filter | Parameters | Description |
| ------ | ---------- | ----------- |
| `components_block_settings` | `$settings`, `$component`, `$type` | Changes the settings passed to `register_block_type()` for a block |
| `components_block_query_args` | `$keys` | The query argument keys allowed in the `query_args` of the posts block |

&nbsp;
## Available blocks

**Atoms:** [Archive Title](#archive-title), [Author](#author), [Breadcrumbs](#breadcrumbs), [Button](#button), [Cart](#cart), [Comments](#comments), [Content](#content), [Copyright](#copyright), [Date](#date), [Description](#description), [Image](#image), [List](#list), [Logo](#logo), [Map](#map), [Menu](#menu), [Meta](#meta), [Modal](#modal), [Pagination](#pagination), [Rate](#rate), [Scroll](#scroll), [Search](#search), [Share](#share), [Sidebar](#sidebar), [Social](#social), [Tabs](#tabs), [Term List](#term-list), [Terms](#terms), [Title](#title), [Type](#type), [Video](#video)

**Molecules:** [Footer](#footer), [Header](#header), [Posts](#posts), [Section](#section), [Slider](#slider)

&nbsp;
# Atoms

## Archive Title
`wpc/archive-title` · Displays the current archive title.

Use it in archive, search and 404 templates. It shows a title for the current archive type, such as *Uncategorized*, *Posts written by: name*, *3 results for: hello* or *404 - Page not found*. See also the [Archive Title properties](https://github.com/makeitworkpress/wp-components/wiki/Atoms#archive-title).

| Setting | Type | Default | Editor control | Description |
| ------- | ---- | ------- | -------------- | ----------- |
| `custom` | string | `""` | Archive Title Settings › Custom Title | A custom title, overwriting the automatic title |
| `types` | object | `[]` | — | The titles per archive type, keyed by the `is_{type}` conditional: `author`, `category`, `day`, `default`, `home`, `month`, `not_found` (404 pages), `search`, `tag`, `tax` and `year` |

Plus the [common settings](#common-settings).


## Author
`wpc/author` · Displays author information with avatar and bio.

Shows the author of the current post. As a block, it only renders on singular pages and within loops of posts (the posts block, the main loop or the core Query Loop block). See also the [Author properties](https://github.com/makeitworkpress/wp-components/wiki/Atoms#author).

| Setting | Type | Default | Editor control | Description |
| ------- | ---- | ------- | -------------- | ----------- |
| `avatar` | string | `""` | — | The avatar html. Defaults to the avatar of the post author |
| `description` | string | `""` | Author Settings › Description | The biography. Defaults to the biography of the post author |
| `image_float` | string<br>`none`, `left`, `right` | `"none"` | Image Settings › Image Float | Floats the avatar |
| `image_rounded` | boolean | `true` | Image Settings › Rounded Image | Rounds the avatar |
| `job_title` | string | `""` | Author Settings › Job Title | A job title below the name |
| `name` | string | `""` | Author Settings › Name | Defaults to the name of the post author |
| `prepend` | string | `""` | Author Settings › Prepend | Prepend the author name with a custom description |
| `schema` | boolean | `true` | Schema › Enable Schema Markup | If schema microdata are used or not |
| `url` | string | `""` | — | The link of the avatar. Defaults to the author archive |

Plus the [common settings](#common-settings).


## Breadcrumbs
`wpc/breadcrumbs` · Displays breadcrumb navigation.

Shows the breadcrumbs of the current page. Works in any template. See also the [Breadcrumbs properties](https://github.com/makeitworkpress/wp-components/wiki/Atoms#breadcrumbs).

| Setting | Type | Default | Editor control | Description |
| ------- | ---- | ------- | -------------- | ----------- |
| `archive` | boolean \| object | `false` | Breadcrumbs Settings › Show Archive Link | Shows the post archive link for posts. Also accepts a ['title' => '', 'url' => ''] array |
| `home` | string | `""` | Breadcrumbs Settings › Home Text | Text for the homepage link |
| `seperator` | string | `"&rsaquo;"` | Breadcrumbs Settings › Separator | The seperator between breadcrumbs |
| `taxonomy` | boolean \| string | `false` | Breadcrumbs Settings › Taxonomy | Shows the terms of a post. True takes the first taxonomy of a post, a string a specific taxonomy |
| `locations` | object | `[]` | — | The titles per location, keyed by the is_{location} conditional |

Plus the [common settings](#common-settings).


## Button
`wpc/button` · A button component with optional icons and link.

Works anywhere. See also the [Button properties](https://github.com/makeitworkpress/wp-components/wiki/Atoms#button).

| Setting | Type | Default | Editor control | Description |
| ------- | ---- | ------- | -------------- | ----------- |
| `icon_after` | string | `""` | Icon Settings › Icon After | Icon after the label |
| `icon_before` | string | `""` | Icon Settings › Icon Before | Icon before the label |
| `icon_visible` | string<br>`standard`, `hover` | `"standard"` | Icon Settings › Icon Visibility | When the icon becomes visible |
| `label` | string | `""` | Button Settings › Label | The button label |
| `size` | string<br>`""`, `none`, `small`, `medium`, `large` | `""` | Button Settings › Size | If none, displays a button without background, border and padding. |

Plus the [common settings](#common-settings).


## Cart
`wpc/cart` · Displays a WooCommerce shopping cart.

Requires WooCommerce. If the cart is not loaded (such as in editor previews), the icon is shown without a count and without the mini cart. See also the [Cart properties](https://github.com/makeitworkpress/wp-components/wiki/Atoms#cart).

| Setting | Type | Default | Editor control | Description |
| ------- | ---- | ------- | -------------- | ----------- |
| `cart` | boolean | `true` | Cart Settings › Show Cart Content | Whether to show the cart content or not |
| `collapse` | boolean | `true` | Cart Settings › Collapse by Default | If we collapse, the cart is hidden by default |
| `icon` | boolean | `true` | Cart Settings › Show Cart Icon | Shows a cart icon. Needed if we have collapsed our cart |

Plus the [common settings](#common-settings).


## Comments
`wpc/comments` · Displays a comments section for posts.

Use it in singular templates. A custom `template` must be a php file inside the theme. See also the [Comments properties](https://github.com/makeitworkpress/wp-components/wiki/Atoms#comments).

| Setting | Type | Default | Editor control | Description |
| ------- | ---- | ------- | -------------- | ----------- |
| `closed_text` | string | `""` | Comments Settings › Closed Text | The text if comments are closed |
| `form` | boolean \| string | `true` | Comments Settings › Show Comment Form | Shows the comment form. Also accepts a custom form string |
| `pagination` | boolean | `true` | Comments Settings › Show Pagination | Shows the pagination of the comments |
| `seperate` | boolean | `false` | Comments Settings › Separate by Type | If comments should be seperated by type |
| `template` | string | `""` | — | Loads a custom comments template, relative to the theme folder |
| `title` | string | `""` | Comments Settings › Title | The title above the comments |

Plus the [common settings](#common-settings).


## Content
`wpc/content` · Displays post content or excerpt.

Shows the content or excerpt of the current post, for example in a single template. A content block that is placed inside the content it renders is skipped. See also the [Content properties](https://github.com/makeitworkpress/wp-components/wiki/Atoms#content).

| Setting | Type | Default | Editor control | Description |
| ------- | ---- | ------- | -------------- | ----------- |
| `content` | string | `""` | — | Allows developers to set their own string of content |
| `schema` | boolean | `true` | Content Settings › Enable Schema Markup | If microdata is rendered or not |
| `type` | string<br>`content`, `excerpt` | `"content"` | Content Settings › Content Type | Displays the full content or the excerpt |

Plus the [common settings](#common-settings).


## Copyright
`wpc/copyright` · Displays a copyright notice.

Works anywhere, typically in a footer. See also the [Copyright properties](https://github.com/makeitworkpress/wp-components/wiki/Atoms#copyright).

| Setting | Type | Default | Editor control | Description |
| ------- | ---- | ------- | -------------- | ----------- |
| `copyright` | string | `"©"` | Copyright Settings › Copyright Symbol | The copyright symbol |
| `date` | string | `""` | Copyright Settings › Year | Defaults to the current year |
| `itemtype` | string | `"http://schema.org/Organization"` | — | schema.org/Organization"], |
| `name` | string | `""` | Copyright Settings › Name | The name after the year. Defaults to the site name |

Plus the [common settings](#common-settings).


## Date
`wpc/date` · Displays the date for a post.

Shows the publish date of the current post. As a block, it only renders on singular pages and within loops of posts. See also the [Date properties](https://github.com/makeitworkpress/wp-components/wiki/Atoms#date).

| Setting | Type | Default | Editor control | Description |
| ------- | ---- | ------- | -------------- | ----------- |
| `date` | string | `""` | Date Settings › Custom Date | Defaults to the date of the current post |
| `icon` | string | `""` | Date Settings › Icon | A Font Awesome icon class before the date, such as `far fa-calendar` |
| `schema` | boolean | `true` | Date Settings › Enable Schema Markup | If microdata is rendered or not |

Plus the [common settings](#common-settings).


## Description
`wpc/description` · Displays a description or subtitle, or the description of the current archive.

Shows its own description. If the description is empty, archive pages show the description of the current archive (category, tag, term, author or post type), except within loops. Disable this with the archive setting. See also the [Description properties](https://github.com/makeitworkpress/wp-components/wiki/Atoms#description).

| Setting | Type | Default | Editor control | Description |
| ------- | ---- | ------- | -------------- | ----------- |
| `archive` | boolean | `true` | Description Settings › Use Archive Description | Uses the description of the current archive if no description is set |
| `description` | string | `""` | Text, edited in the block itself | Defaults to the description of the current archive, such as a category or author |
| `schema` | boolean | `true` | Description Settings › Enable Schema Markup | If microdata is rendered or not |
| `tag` | string<br>`p`, `span`, `div` | `"p"` | Description Settings › HTML Tag | The html tag. Archive descriptions always use a `div`, as they contain paragraphs |

Plus the [common settings](#common-settings).


## Image
`wpc/image` · Displays a featured image.

Shows an attachment, an image from a meta key or the featured image of the current post (or the post set in `post`). See also the [Image properties](https://github.com/makeitworkpress/wp-components/wiki/Atoms#image).

| Setting | Type | Default | Editor control | Description |
| ------- | ---- | ------- | -------------- | ----------- |
| `enlarge` | boolean | `false` | Image Settings › Enlarge on Click | Slightly enlarges the image on hover |
| `image` | integer \| string | `""` | MediaUpload | An attachment id, image html or a meta key that holds an attachment id. Defaults to the featured image |
| `link` | string | `""` | Image Settings › Link | A custom link from the image. Also accepts 'post' to load the permalink for the post |
| `post` | integer \| string \| null | `null` | — | The post to retrieve the featured image from |
| `schema` | boolean | `true` | Image Settings › Enable Schema Markup | If microdata is rendered or not |
| `size` | string | `"large"` | Image Settings › Size | The image size, such as `thumbnail`, `medium`, `large` or `full` |

Plus the [common settings](#common-settings).


## List
`wpc/list` · Displays a list of items with icons.

Works anywhere. The items are set in the code editor. See also the [List properties](https://github.com/makeitworkpress/wp-components/wiki/Atoms#list).

| Setting | Type | Default | Editor control | Description |
| ------- | ---- | ------- | -------------- | ----------- |
| `grid_gap` | string | `"default"` | List Settings › Grid Gap | The gap between items in a grid |
| `hover_item` | string | `""` | List Settings › Hover Effect | A hover.css class applied to each item. Requires hover to be set true in Boot(). |
| `items` | array | `[]` | — | The list items, each as `{"title": "", "description": "", "icon": "", "link": "", "column": ""}` |
| `title_tag` | string<br>`h2`, `h3`, `h4`, `h5`, `h6`, `p`, `div`, `span`, `strong` | `"h4"` | List Settings › Title Tag | The html tag of the item titles |

Plus the [common settings](#common-settings).


## Logo
`wpc/logo` · Displays the site logo or title.

Shows the custom logo of the theme or the site title. Separate logos for mobile, tablet and transparent headers are set in the code editor as attachment ids. See also the [Logo properties](https://github.com/makeitworkpress/wp-components/wiki/Atoms#logo).

| Setting | Type | Default | Editor control | Description |
| ------- | ---- | ------- | -------------- | ----------- |
| `alt` | string | `""` | Logo Settings › Alt Text | The alt text of the logo |
| `default` | integer \| object | `0` | MediaUpload | The default logo. Defaults to the custom logo of the theme |
| `default_transparent` | integer \| object | `{"src": "", "height": "", "width": ""}` | — | The logo for transparent headers |
| `mobile` | integer \| object | `{"src": "", "height": "", "width": ""}` | — | The logo for mobile display |
| `mobile_transparent` | integer \| object | `{"src": "", "height": "", "width": ""}` | — | The logo for transparent headers on mobile |
| `mode` | string<br>`logo`, `title` | `"logo"` | Logo Settings › Mode | Displays the site logo or the site title |
| `schema` | boolean | `true` | Logo Settings › Enable Schema Markup | If microdata is rendered or not |
| `size` | string | `"medium"` | Logo Settings › Size | The image size of the logo |
| `tablet` | integer \| object | `{"src": "", "height": "", "width": ""}` | — | The logo for tablet display |
| `tablet_transparent` | integer \| object | `{"src": "", "height": "", "width": ""}` | — | The logo for transparent headers on tablets |
| `title` | string | `""` | Logo Settings › Title | The title when the mode is title. Defaults to the site name |
| `url` | string | `""` | — | The link of the logo. Defaults to the home url |

Plus the [common settings](#common-settings).


## Map
`wpc/map` · Displays a map with Google Maps or OpenStreetMap (MapLibre).

Shows a map with markers. The `google` type requires a Google Maps API key (the `maps` option of `Boot`). The `maplibre` (or `openstreetmap`) type uses free OpenFreeMap tiles and needs no key. Markers can be clustered and can use an address, which is geocoded on the server. See also the [Map properties](https://github.com/makeitworkpress/wp-components/wiki/Atoms#map).

| Setting | Type | Default | Editor control | Description |
| ------- | ---- | ------- | -------------- | ----------- |
| `center` | object | `{"lat": "52.090736", "lng": "5.121420"}` | Map Settings › Latitude | The center of the map, as `{"lat": "", "lng": ""}` |
| `cluster` | boolean \| object | `false` | Map Settings › Cluster Markers | Clusters markers. Accepts true or ['radius' => 50, 'max_zoom' => 14] |
| `fit` | boolean | `true` | Map Settings › Fit to Markers | Fits the map to the markers |
| `id` | string | `"wpcDefaultMap"` | Map Settings › Map ID | The global javascript variable to which map configurations are saved |
| `markers` | array | `[]` | — | Use ['lat' => $lat, 'lng' => $lng, 'icon' => 'icon.png'] or ['address' => $address, 'icon' => 'icon.png']. Optionally with a 'title'. |
| `styles` | string | `"[]"` | Map Settings › Map Style | Google: custom map styles as JSON. MapLibre: a style name (liberty, bright, positron, dark, fiord), style url or style JSON |
| `type` | string<br>`google`, `maplibre`, `openstreetmap`, `osm` | `"google"` | Map Settings › Map Type | The map type |
| `zoom` | integer | `12` | Map Settings › Zoom Level | The zoom level of the map |

Plus the [common settings](#common-settings).


## Menu
`wpc/menu` · Displays a WordPress navigation menu.

Shows a WordPress menu, by `theme_location` or `menu` in the args. Without a menu, WordPress shows a list of pages. See also the [Menu properties](https://github.com/makeitworkpress/wp-components/wiki/Atoms#menu).

| Setting | Type | Default | Editor control | Description |
| ------- | ---- | ------- | -------------- | ----------- |
| `args` | object | `[]` | — | The `wp_nav_menu()` arguments. Blocks may use `after`, `before`, `container`, `container_aria_label`, `container_class`, `container_id`, `depth`, `item_spacing`, `link_after`, `link_before`, `menu`, `menu_class`, `menu_id` and `theme_location` |
| `collapse` | boolean | `false` | Menu Settings › Collapse by Default | Collapses to the mobile menu by default, expandable by clicking |
| `dropdown` | boolean | `true` | Menu Settings › Show Dropdowns | Set to false to remove dropdowns |
| `hamburger` | string \| boolean | `"mobile"` | Menu Settings › Hamburger Menu | Accepts mobile (767px), tablet (1080px), always or false (never) |
| `indicator` | boolean | `true` | Menu Settings › Show Submenu Indicator | Shows an indicator if a menu item has a submenu |
| `menu` | string | `""` | — | A rendered menu, overriding the args |
| `view` | string<br>`default`, `dark`, `fixed`, `left`, `right` | `"default"` | Menu Settings › View | The display of the menu |

Plus the [common settings](#common-settings).


## Meta
`wpc/meta` · Displays raw post metadata.

Shows a meta value of the current post (or the post in `id`). Blocks only show public meta of published posts. See also the [Meta properties](https://github.com/makeitworkpress/wp-components/wiki/Atoms#meta).

| Setting | Type | Default | Editor control | Description |
| ------- | ---- | ------- | -------------- | ----------- |
| `after` | string | `""` | Meta Settings › After | Custom string echoed after the meta information |
| `before` | string | `""` | Meta Settings › Before | Custom string echoed before the meta information |
| `key` | string | `""` | Meta Settings › Meta Key | Key for retrieving meta information |
| `id` | integer | `0` | — | The post id. Defaults to the current post |
| `meta` | string | `""` | Meta Settings › Custom Value | The meta information itself |

Plus the [common settings](#common-settings).


## Modal
`wpc/modal` · Displays a modal popup.

A modal that is hidden by default and has a close button. Show it with your own script, for example by setting its display to block. See also the [Modal properties](https://github.com/makeitworkpress/wp-components/wiki/Atoms#modal).

| Setting | Type | Default | Editor control | Description |
| ------- | ---- | ------- | -------------- | ----------- |
| `content` | string | `""` | Modal Settings › Content | The html content of the modal |

Plus the [common settings](#common-settings).


## Pagination
`wpc/pagination` · Displays pagination links.

Use it in archive templates, where it paginates the main query. The `post` type shows the previous and next post on single pages. See also the [Pagination properties](https://github.com/makeitworkpress/wp-components/wiki/Atoms#pagination).

| Setting | Type | Default | Editor control | Description |
| ------- | ---- | ------- | -------------- | ----------- |
| `format` | string | `"/page/%#%"` | Pagination Settings › URL Format | The url format of the page links |
| `next` | string | `"&rsaquo;"` | Pagination Settings › Next Text | The text of the next link |
| `pagination` | string | `""` | — | Custom pagination html |
| `prev` | string | `"&lsaquo;"` | Pagination Settings › Previous Text | The text of the previous link |
| `size` | integer | `2` | Pagination Settings › Pages to Show | The number of page links on each side of the current page |
| `type` | string<br>`numbers`, `arrows`, `post` | `"numbers"` | Pagination Settings › Type | Arrows, numbers or post (for in post navigation) |

Plus the [common settings](#common-settings).


## Rate
`wpc/rate` · Displays a star rating component.

A star rating for the current post (or the post in `id`). Visitors can rate with ajax; ratings are stored in the post meta `components_rating` and `components_rating_count`. See also the [Rate properties](https://github.com/makeitworkpress/wp-components/wiki/Atoms#rate).

| Setting | Type | Default | Editor control | Description |
| ------- | ---- | ------- | -------------- | ----------- |
| `author` | string | `""` | Schema Settings › Author Name | The author for the schema.org rating |
| `author_type` | string | `"http://schema.org/Person"` | Schema Settings › Author Type | schema.org/Person"], |
| `count` | integer \| string \| null | `null` | — | Defaults to the stored rating count of the post |
| `id` | integer \| string \| null | `null` | — | The id for the given post. Defaults to the current post |
| `max` | integer | `5` | Rating Settings › Maximum Stars | The maximum rating |
| `min` | integer | `0` | Rating Settings › Minimum Rating | The minimum rating |
| `rate` | boolean | `true` | Rating Settings › Allow Voting | Allows visitors to rate |
| `reviewed` | string | `""` | Schema Settings › Item Reviewed | The title for the item reviewed |
| `schema` | boolean | `true` | Schema Settings › Enable Schema.org Markup | If microdata is rendered or not. Also removes schematic attributes |
| `value` | number \| string \| null | `null` | Rating Settings › Initial Value | Defaults to the stored rating of the post |

Plus the [common settings](#common-settings).


## Scroll
`wpc/scroll` · Displays a scroll-down or scroll-to-top button.

A button that scrolls down, or to the top. See also the [Scroll properties](https://github.com/makeitworkpress/wp-components/wiki/Atoms#scroll).

| Setting | Type | Default | Editor control | Description |
| ------- | ---- | ------- | -------------- | ----------- |
| `icon` | string | `""` | Scroll Settings › Icon Class | The Font Awesome icon class |
| `top` | boolean | `false` | Scroll Settings › Scroll to Top | Makes it a scroll to top atom |

Plus the [common settings](#common-settings).


## Search
`wpc/search` · Displays a search form with optional AJAX.

A search form, with optional live (ajax) results. See also the [Search properties](https://github.com/makeitworkpress/wp-components/wiki/Atoms#search).

| Setting | Type | Default | Editor control | Description |
| ------- | ---- | ------- | -------------- | ----------- |
| `ajax` | boolean | `false` | Search Settings › Enable AJAX Search | Enables the ajax live search |
| `all` | string | `""` | Search Settings › View All Text | The text for the link to all search results |
| `collapse` | boolean | `false` | Search Settings › Collapsible | If collapsed, only shows a search icon that opens a form upon click |
| `form` | string | `""` | — | The search form html. Defaults to get_search_form() |
| `link` | string | `""` | — | The link to all search results |
| `types` | array | `[]` | — | Post types to include in search |

Plus the [common settings](#common-settings).


## Share
`wpc/share` · Displays social sharing buttons.

Sharing buttons for the current page. Use it in singular templates. See also the [Share properties](https://github.com/makeitworkpress/wp-components/wiki/Atoms#share).

| Setting | Type | Default | Editor control | Description |
| ------- | ---- | ------- | -------------- | ----------- |
| `color_background` | boolean | `true` | Share Settings › Color Background | Uses the colors of the networks as background |
| `enabled` | array | see PHP API docs | — | The enabled networks: `facebook`, `x`, `linkedin`, `pinterest`, `reddit`, `whatsapp` and custom networks |
| `fixed` | boolean | `false` | Share Settings › Fixed Position | Fixes the buttons to the side of the screen |
| `hover_item` | string | `""` | Share Settings › Hover Effect | A hover.css class applied to each item. Requires hover to be set true in Boot(). |
| `image` | string \| null | `null` | — | The shared image url. Defaults to the featured image |
| `networks` | object | `[]` | — | Custom networks, keyed by network, with an url, icon and optional title |
| `share` | string | `""` | Share Settings › Share Label | The label in front of the buttons |
| `size` | string | `"large"` | — | The size of the shared featured image |
| `source` | string \| null | `null` | — | Defaults to the site name |
| `title` | string \| null | `null` | — | The url encoded shared title. Defaults to the post title |
| `url` | string \| null | `null` | — | The url encoded shared url. Defaults to the permalink |
| `via` | string | `""` | Share Settings › X Via | The X (Twitter) account for the via parameter |

Plus the [common settings](#common-settings).


## Sidebar
`wpc/sidebar` · Displays a WordPress sidebar with widgets.

Shows one or more widget areas. Set the sidebar ids in the code editor. See also the [Sidebar properties](https://github.com/makeitworkpress/wp-components/wiki/Atoms#sidebar).

| Setting | Type | Default | Editor control | Description |
| ------- | ---- | ------- | -------------- | ----------- |
| `sidebars` | array | `[]` | — | The sidebar ids |

Plus the [common settings](#common-settings).


## Social
`wpc/social` · Displays social media profile links.

Links to social profiles. Set the urls per network in the code editor. See also the [Social properties](https://github.com/makeitworkpress/wp-components/wiki/Atoms#social).

| Setting | Type | Default | Editor control | Description |
| ------- | ---- | ------- | -------------- | ----------- |
| `color_background` | boolean | `true` | Social Settings › Color Background | Uses the colors of the networks as background |
| `hover_item` | string | `""` | Social Settings › Hover Effect | A hover.css class applied to each item. Requires hover to be set true in Boot(). |
| `icons` | object | see PHP API docs | — | The Font Awesome icon classes per network |
| `titles` | object | `[]` | — | Titles per network |
| `urls` | object | `[]` | — | Urls per network, as network => url |

Plus the [common settings](#common-settings).


## Tabs
`wpc/tabs` · Displays tabbed content sections.

Tabs with content. Set the tabs in the code editor, each as `{"title": "", "content": "", "icon": "", "link": ""}`. See also the [Tabs properties](https://github.com/makeitworkpress/wp-components/wiki/Atoms#tabs).

| Setting | Type | Default | Editor control | Description |
| ------- | ---- | ------- | -------------- | ----------- |
| `hover_item` | string | `""` | Tabs Settings › Hover Effect | A hover.css class applied to each item. Requires hover to be set true in Boot(). |
| `tabs` | object \| array | `[]` | — | Tabs keyed by an id, each with content, icon, link or title |

Plus the [common settings](#common-settings).


## Term List
`wpc/termlist` · Displays terms related to a post.

Shows the terms of the current post, such as its categories and tags. Use it in single templates or loops. See also the [Term List properties](https://github.com/makeitworkpress/wp-components/wiki/Atoms#termlist).

| Setting | Type | Default | Editor control | Description |
| ------- | ---- | ------- | -------------- | ----------- |
| `id` | integer | `0` | — | The post id. Defaults to the current post |
| `schema` | boolean | `true` | Term List Settings › Enable Schema Markup | Whether to incorporate schema.org microdata or not |
| `taxonomies` | object | `[]` | — | Format: 'category' => ['after' => '', 'before' => '', 'icon' => '', 'schema' => 'genre', 'seperator' => ', '] |

Plus the [common settings](#common-settings).


## Terms
`wpc/terms` · Displays clickable terms from a taxonomy.

Shows a list of terms of a taxonomy (with the `get_terms()` arguments in `args`). Defaults to tags (`post_tag`). See also the [Terms properties](https://github.com/makeitworkpress/wp-components/wiki/Atoms#terms).

| Setting | Type | Default | Editor control | Description |
| ------- | ---- | ------- | -------------- | ----------- |
| `after` | string | `""` | Terms Settings › After | Content after each term |
| `args` | object | `{"taxonomy": "post_tag"}` | — | Arguments for get_terms |
| `before` | string | `""` | Terms Settings › Before | Content before each term |
| `hover_item` | string | `""` | Terms Settings › Hover Effect | A hover.css class applied to each item. Requires hover to be set true in Boot(). |
| `seperator` | string | `"/"` | Terms Settings › Separator | Content that seperates terms |
| `terms` | array | `[]` | — | A custom array of terms |
| `term_style` | string<br>`normal`, `button` | `"normal"` | Terms Settings › Term Style | Displays the terms as normal links or buttons |

Plus the [common settings](#common-settings).


## Title
`wpc/title` · A title/heading component with optional link.

Shows its own title, or the title of the current post if empty. See also the [Title properties](https://github.com/makeitworkpress/wp-components/wiki/Atoms#title).

| Setting | Type | Default | Editor control | Description |
| ------- | ---- | ------- | -------------- | ----------- |
| `link` | string | `""` | Title Settings › Link URL | Custom link or 'post' to link to the post directly |
| `schema` | boolean | `true` | Title Settings › Enable Schema Markup | If microdata is rendered or not |
| `tag` | string<br>`h1`, `h2`, `h3`, `h4`, `h5`, `h6` | `"h1"` | Title Settings › Heading Level | The heading level |
| `title` | string | `""` | Text, edited in the block itself | Defaults to the title of the current post |

Plus the [common settings](#common-settings).


## Type
`wpc/type` · Displays the post type label.

Shows the post type of the current post. See also the [Type properties](https://github.com/makeitworkpress/wp-components/wiki/Atoms#type).

| Setting | Type | Default | Editor control | Description |
| ------- | ---- | ------- | -------------- | ----------- |
| `name` | string | `""` | Post Type Settings › Custom Label | The displayed name. Defaults to the singular name of the post type |
| `type` | string | `""` | Post Type Settings › Post Type | The post type. Defaults to the type of the current post |

Plus the [common settings](#common-settings).


## Video
`wpc/video` · Displays an embedded video.

Shows a video from a url (such as YouTube or Vimeo), an embed code or a video tag, responsive and with optional schema.org data. See also the [Video properties](https://github.com/makeitworkpress/wp-components/wiki/Atoms#video).

| Setting | Type | Default | Editor control | Description |
| ------- | ---- | ------- | -------------- | ----------- |
| `date` | string | `""` | Schema Settings › Upload Date | The schematic upload date for a video |
| `description` | string | `""` | Schema Settings › Description | The schematic description for the video |
| `name` | string | `""` | Schema Settings › Video Name | The schematic name for the video |
| `placer` | string | `"atom-video-placer"` | — | The container class for the video, uses the 56.25% padding rule to make the video responsive |
| `schema` | boolean | `true` | Schema Settings › Enable Schema Markup | If microdata is rendered or not |
| `thumbnail` | string | `""` | Video Settings › Thumbnail URL | The schematic thumbnail url for the video |
| `video_height` | string \| integer | `""` | Video Settings › Height | The height of the video |
| `video_width` | string \| integer | `""` | Video Settings › Width | The width of the video |

Plus the [common settings](#common-settings).


&nbsp;
# Molecules

## Footer
`wpc/footer` · Displays a WordPress footer with sidebars and atoms.

A site footer with widget areas (`sidebars`) and atoms in the socket. See also the [Footer properties](https://github.com/makeitworkpress/wp-components/wiki/Molecules#footer).

| Setting | Type | Default | Editor control | Description |
| ------- | ---- | ------- | -------------- | ----------- |
| `atoms` | array | `[]` | — | Atoms in the footer socket, each as ['atom' => 'name', 'properties' => []] |
| `container` | boolean | `true` | Footer Settings › Use Container | Wrap this component in a container |
| `grid_gap` | string | `"default"` | Footer Settings › Grid Gap | The gap between the sidebars |
| `sidebars` | object | `[]` | — | The sidebar ids as keys and the grid class as value |

Plus the [common settings](#common-settings).


## Header
`wpc/header` · Displays a WordPress header with navigation and atoms.

A site header with atoms in the main, top and socket (bottom) part, for example a logo, menu and search. See also the [Header properties](https://github.com/makeitworkpress/wp-components/wiki/Molecules#header).

| Setting | Type | Default | Editor control | Description |
| ------- | ---- | ------- | -------------- | ----------- |
| `atoms` | array | `[]` | — | The atoms in the main part of the header |
| `container` | boolean | `true` | Header Settings › Use Container | Wrap this component in a container |
| `fixed` | boolean | `true` | Header Settings › Fixed Position | If we have a fixed header |
| `headroom` | boolean | `false` | Scroll Effects › Headroom Effect | If we apply a headroom effect to the header |
| `shrink` | boolean | `false` | Scroll Effects › Shrink on Scroll | Shrink the header when scrolling |
| `socket_atoms` | array | `[]` | — | An extra bottom part in the header |
| `transparent` | boolean | `false` | Header Settings › Transparent | If the header is transparent |
| `top_atoms` | array | `[]` | — | An extra top part in the header |

Plus the [common settings](#common-settings).


## Posts
`wpc/posts` · Displays a post grid or list with customizable atoms.

A list or grid of posts with its own query (`query_args`), or the posts of the current page with **Inherit Query** (such as an archive or search results). Supports ajax pagination and infinite scroll. See also the [Posts properties](https://github.com/makeitworkpress/wp-components/wiki/Molecules#posts).

| Setting | Type | Default | Editor control | Description |
| ------- | ---- | ------- | -------------- | ----------- |
| `ajax` | boolean | `true` | Pagination › AJAX Pagination | To paginate using ajax |
| `filter` | boolean \| object | `false` | — | Adds a terms filter. Accepts the properties for the terms atom |
| `grid_gap` | string | `"default"` | Posts Settings › Grid Gap | The gap between posts |
| `infinite` | boolean | `false` | Pagination › Infinite Scroll | To allow infinite scroll |
| `inherit` | boolean | `false` | Posts Settings › Inherit Query | Uses the current (main) query, such as the posts of an archive or search. Overrides query and query_args |
| `none` | string | `""` | No Results › No Posts Message | The text if no posts are found |
| `pagination` | object \| boolean | `{"type": "numbers"}` | — | The properties for the pagination atom, or `false` to disable. Custom queries on non-singular pages paginate with `?wpc_page=n` |
| `post_properties` | object | `[]` | — | The properties of each post, such as `header_atoms`, `content_atoms`, `footer_atoms`, `image` and `grid` |
| `query` | object \| null | `null` | — | A custom `WP_Query`. Only available through PHP |
| `query_args` | object | `[]` | — | The `WP_Query` arguments. In blocks restricted to published posts of public post types (maximum 100 per page) |
| `schema` | boolean | `true` | Posts Settings › Enable Schema Markup | If microdata is rendered or not |
| `view` | string | `"list"` | Posts Settings › View | Type of display. Accepts list, grid or a custom class |
| `wrapper` | string | `""` | — | Wrapper class for posts |

Plus the [common settings](#common-settings).


## Section
`wpc/section` · Displays a section with columns, atoms and molecules.

A section with atoms, molecules and columns, optionally with a background, overlay, video or parallax effect. See also the [Section properties](https://github.com/makeitworkpress/wp-components/wiki/Molecules#section).

| Setting | Type | Default | Editor control | Description |
| ------- | ---- | ------- | -------------- | ----------- |
| `atoms` | array | `[]` | — | Atoms within the section |
| `columns` | array | `[]` | — | Columns as ['column' => 'half', 'atoms' => [['atom' => 'name']], 'molecules' => []] |
| `container` | boolean | `true` | Section Settings › Use Container | Wrap this component in a container |
| `custom_action` | string | `""` | Additional Options › Custom Action Hook | Adds custom actions next to the default section hooks. This value is sanitized. |
| `grid_gap` | string | `"default"` | Section Settings › Grid Gap | The grid gap, if a grid is enabled |
| `molecules` | array | `[]` | — | Molecules within the section |
| `tag` | string<br>`section`, `header`, `footer`, `main`, `div` | `"section"` | Section Settings › HTML Tag | The html tag of the section |
| `scroll` | boolean \| object | `false` | Additional Options › Show Scroll Button | Renders a scroll down button. Also accepts the properties for the scroll atom |

Plus the [common settings](#common-settings).


## Slider
`wpc/slider` · Displays a slider/carousel with slides containing atoms.

A slider (Tiny Slider) with slides that contain atoms, an image or a video. Tiny Slider is only loaded on pages with a slider. See also the [Slider properties](https://github.com/makeitworkpress/wp-components/wiki/Molecules#slider).

| Setting | Type | Default | Editor control | Description |
| ------- | ---- | ------- | -------------- | ----------- |
| `options` | object | see PHP API docs | — | Tiny Slider options |
| `schema` | boolean | `true` | Additional Options › Enable Schema Markup | If microdata is rendered or not |
| `scroll` | boolean \| object | `false` | Additional Options › Show Scroll Button | Adds a scroll down button. Also accepts the properties for the scroll atom |
| `slides` | array | `[]` | — | The slides, each as `{"atoms": [], "image": {}, "video": {}, "attributes": {}}` |
| `thumbnail_size` | string | `""` | Additional Options › Thumbnail Size | The size for thumbnails. If set, enables thumbnail navigation. Requires attachment ids for slide images. |

Plus the [common settings](#common-settings).

