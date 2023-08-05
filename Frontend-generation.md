You can use the QRaft generator at any time from the frontend thanks to the dedicated global variable.

Calling the variable will return whether a raw HTML _<img>_ tag, or an error as a simple string.

## Basic usage

**`{{ craft.qraft.qr("Hello world") }}`**

In this example, QRaft will:
1. Encode the string `Hello world` in a default black on white QR code ;
2. Take the default image size as defined in the plugin settings ;
3. Return the file in a raw _<img>_ HTML tag

## Advanced use
You can pass your customization options in a twig object as a second optional argument.
Available options are :
* `size` - Supports from 76 to 1000 pixels (int) ;
* `format`- Supports `"png"`, `"svg"` or `"webp"` ;
* `foregroundColor` – Hexadecimal, with or without the `#` symbol (string) ;
* `backgroundColor` – Hexadecimal, with or without the `#` symbol (string) ;
* `foregroundOpacity` – A range from 0% to 100% (int) ;
* `noBackground` – Whether you want the background to be transparent (bool) ;
* `alt` - The _alt_ attribute for the returned _<img>_ tag (string) ;
* `class` – The _class_ attribute for the returned _<img>_ tag, useful if you need to style it in any way (string) ;

Example:

    {{ craft.qraft.qr("Hello world, but in yellow", {
        size: 720,
        format: 'webp',
        foregroundColor: '#ffea00',
        backgroundColor: '000000',
        foregroundOpacity: 88,
        alt: 'My yellow QR code'
    }) }}