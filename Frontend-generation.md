You can use the QRaft generator at any time on the frontend thanks to its dedicated global variable.
It accepts 2 arguments as shown below, the first being the content itself (mandatory), the second being the options, passed as a twig object (optional).

Calling the variable will wether return a raw html img tag, or an error as a simple string.

## Basic usage
`{{ craft.qraft.qr("Hello world") }}`
In this example, QRaft will:
1. Encode the string `Hello world` in a default black on white QR code ;
2. Take the default image size as defined in the plugin settings ;
3. Return the file in a raw _<img>_ HTML tag

## Advanced use
You can pass your customization options in a twig object as a second optional argument.
Available options are :
> `size` - Supports from 76 to 1000 pixels (int) ;
> `format`- Supports `"png"`, `"svg"` or `"webp"` ;
> `foregroundColor` – Hexadecimal, with or without the `#` symbol ;
> `backgroundColor` – Hexadecimal, with or without the `#` symbol ;
> `foregroundOpacity` – A range from 0% to 100% (int) ;
> `noBackground` – Whether you want the background to be transparent (bool) ;
> `alt` - The _alt_ attribute for the returned _<img>_ tag (string) ;
> `class` – The _class_ attribute for the returned _<img>_ tag, useful if you need to style it in any way (string)