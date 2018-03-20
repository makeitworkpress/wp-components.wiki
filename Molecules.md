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

## Footer
Displays a site footer, usually the bottom part of a website. The footer consists of one section which may display sidebar, and a lower socket section with can contain several atoms.

| Property | Type | Description| Default Values |
| -------------|-------------|-------------|-----|
| attributes | array | The custom properties for the footer | ``['itemscope' => 'itemscope', 'itemtype' => 'http://schema.org/WPFooter']`` |
| atoms | boolean or array | The atoms displayed in the socket. See [rendering atoms](https://github.com/makeitworkpress/wp-components/wiki/Molecules#rendering-atoms-inside-a-molecule) | false |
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