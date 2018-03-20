Each atom or molecule can have a set of common properties which affect the wrapper of the given atom or molecule.

| Property | Type | Description | Supported Values |
| -------- | ---- | ----------- | -------- |
| attributes | array | The html attributes of this molecule or atom | Any. For inline styles and data attributes, use a multidimensional array. See the example. |
| align | string | The text alignment | 'center', 'left', 'right' |
| animation | string | The component's animation | 'fadein', 'fadeindown', 'slideinleft', 'slideinright' |
| appear | string | How a component appears through scroll reveal | 'bottom', 'left', 'right', 'top' |

## Example
The following example renders a site header with a blue border, green background, which animates through fade-in and appears at the bottom when scrolling. It will have a class site-header and an inline style of margin-top: 40px and a data-src of https://www.destination.com. 