A molecule is a modular component or section of a website, such as a footer, header or grid of posts.

Each molecule has unique properties, besides the [common properties](https://github.com/makeitworkpress/wp-components/wiki/Common-Properties) you may give to each molecule. These are listed here. These properties also have default values.

Contrary to an atom, a molecule may contain several atoms inside itself. This is where the real power of a molecule lays, as you can display any of the atoms inside a molecule.

### Rendering a Molecule
A set of properties is defined while rendering an atom in the following way:
```php
MakeitWorkPress\WP_Components\Build::molecule( string $moleculename, array $properties );
```

The second parameter is the properties for the given atom. Properties are always in the form of an array. 

The following gives an example for rendering a site header, which is fixed to the top and displays a logo and menu atom.

```php
MakeitWorkPress\WP_Components\Build::molecule( 
    'header', 
    [
         'atoms' => [
              'logo' => [
                  'atom'       => 'logo', 
                  'properties' => [
                      'default' => ['src' => 'http://www.url.com/logo.jpg', 'height' => 80, 'width' => 240]
                   ]
              ],
              'menu' => [
                  'atom' => 'menu', 
                  'properties' => ['args' => ['theme_location' => 'main']]
              ]
         ], 
         'fixed' => true
    ] 
);
```

### Rendering atoms inside a molecule
If a molecule supports to render atoms, they are often a property of that molecule. They are always formatted in the following way:

```php
[
    'key_for_atom' => ['atom' => string $atomname, 'properties' => array $atomproperties]
]
```
To see this in action, please look to the example of the site header before.

&nbsp;
## Footer
Displays a site footer, usually the bottom part of a website. The footer consists of one section which may display sidebar, and a lower socket section with can contain several atoms.

| Property | Type | Description| Default Values |
| -------------|-------------|-------------|-----|
| attributes | array | The custom properties for the footer | ``['itemscope' => 'itemscope', 'itemtype' => 'http://schema.org/WPFooter']`` |
| atoms | boolean or array | The atoms displayed in the socket. See [rendering atoms](https://github.com/makeitworkpress/wp-components/wiki/Molecules#rendering-atoms-inside-a-molecule). | ``false`` |
| container | boolean | Whether the footer's content should be contained inside a container of be full-width | ``true`` |
| sidebars | array | Contains an array of sidebars, with sidebar names/ids as keys and grid classes as values. Grid classes support the grid classes as provided by WP Components. Also see the example below. | ``[]`` |

### Example of rendering a footer
The following displays a footer with two sidebars and a socket with a copyright message floating left and a menu floating right.

```php
MakeitWorkPress\WP_Components\Build::molecule( 
    'footer', 
    [
         'atoms' => [
              'copyright' => [
                  'atom'       => 'copyright', 
                  'properties' => ['float' => 'left', 'name'  => 'Organization Name']
              ],
              'menu' => [
                  'atom' => 'menu', 
                  'properties' => ['args' => ['theme_location' => 'footer'], 'float' => 'right']
              ]
         ], 
         'sidebars' => [
             'footer_one' => 'components-half-grid',
             'footer_two' => 'components-half-grid' 
         ]
    ] 
);
```

&nbsp;
##Header
Displays a site header

| Property | Type | Description| Default Values |
| -------------|-------------|-------------|-----|
| atoms | array | The atoms displayed in the middle part of the header. See [rendering atoms](https://github.com/makeitworkpress/wp-components/wiki/Molecules#rendering-atoms-inside-a-molecule). | ``[]`` |
| attributes | array | The custom properties for the header | ``['class' => 'molecule-header-top', 'itemscope' => 'itemscope', 'itemtype' => 'http://schema.org/WPHeader']`` |
| container | boolean | Whether the header's content should be contained inside a container of be full-width | ``true`` |
| fixed | boolean | Whether the header should stick to top or not. | ``true`` |
| headRoom | boolean | Whether the header should hide when scrolling down, but display when scrolling up. | ``false`` |
| socketAtoms | array | The atoms displayed in the bottom part of the header. See [rendering atoms](https://github.com/makeitworkpress/wp-components/wiki/Molecules#rendering-atoms-inside-a-molecule). | ``[]`` |
| topAtoms | array | The atoms displayed in the top part of the header. See [rendering atoms](https://github.com/makeitworkpress/wp-components/wiki/Molecules#rendering-atoms-inside-a-molecule). | ``[]`` |
| transparent | boolean | Whether the header should be transparent or not. | ``false`` |

&nbsp;
##Post Footer
Displays the footer within a post article

| Property | Type | Description| Default Values |
| -------------|-------------|-------------|-----|
| atoms | array | The atoms displayed in the post footer. See [rendering atoms](https://github.com/makeitworkpress/wp-components/wiki/Molecules#rendering-atoms-inside-a-molecule). | ``[]`` |
| container | boolean | Whether the post footer's content should be contained inside a container of be full-width | ``true`` |

&nbsp;
##Post Header
Displays the header within a post article

| Property | Type | Description| Default Values |
| -------------|-------------|-------------|-----|
| atoms | boolean or array | The atoms displayed in the post header. See [rendering atoms](https://github.com/makeitworkpress/wp-components/wiki/Molecules#rendering-atoms-inside-a-molecule). | ``['title' => ['atom' => 'title', 'properties' => ['tag' => 'h1', 'attributes' => ['class' => 'entry-title']]]]`` |
| container | boolean | Whether the post headers's content should be contained inside a container of be full-width | ``true`` |
| scroll | boolean | Whether to show a scroll down button at the bottom of the post header or not | ``false`` |