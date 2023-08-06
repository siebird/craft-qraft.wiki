You can easily integrate your plugin with QRaft by using its dedicated endpoint to create and import QR codes into your custom solutions.

# Process
Request a QR code filepath by calling the appropriate service:

    use orbital-flight\qraft\Qraft;

    $content = "Hello world!";
    $options = [
        "size" => 550,
        "format" => 'svg',
        "foregroundColor" => '007580',
    ];

    $qrFilePath = Qraft::$plugin->generator->qr($content, $options);

The `$options` array is optional. Without it, QRaft will default the QR to the neutral black and white and use the size defined in the plugin settings.
All available options are described on the ["Frontend generation" page](Frontend-generation), as the Twig variable uses this very service itself.

# Working with the result

`Qraft::$plugin->generator->qr($content, $options)` returns the filepath of the generated QR code, saved in Craft's temporary folder with a unique name. 
