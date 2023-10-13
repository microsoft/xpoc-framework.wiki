# Cross-Platform Origin of Content (XPOC) framework Onboarding

Here are some resources related to the Cross-Platform Origin of Content (XPOC) framework for stakeholders, deployers, and developers to explore.

## Learning more about the framework
* Read the introductory [blog post](https://christianpaquin.github.io/2023-09-08-xpoc-framework.html).
* Watch the [technical overview](https://www.youtube.com/watch?v=G9OGrOpNif8) and [demo](https://www.youtube.com/watch?v=PNn_ex_J-YA) videos.
* Read the [framework specification](https://microsoft.github.io/xpoc-framework/xpoc-specification.html), [platform guidelines](https://microsoft.github.io/xpoc-framework/platforms.html), and [FAQ](https://microsoft.github.io/xpoc-framework/FAQ.html).

## Trying it out

The best way to learn about the framework is to try it hands-on.

### Manifest creation

Create a XPOC manifest for your or your organization’s accounts and content (see this [wiki entry](https://github.com/microsoft/xpoc-framework/wiki/Create-a-XPOC-manifest) and [sample tools demo](https://www.youtube.com/watch?v=OVyOKU8qfQM) for more details):
* Using a text editor, following [an example](https://christianpaquin.github.io/xpoc-manifest.json). Review the [framework specification](https://microsoft.github.io/xpoc-framework/xpoc-specification.html) and [platform guidelines](https://microsoft.github.io/xpoc-framework/platforms.html) for manifest content and format.
* Using the sample [easy manifest creator](https://microsoft.github.io/xpoc-framework/sample-portal/xpoc-ez-creator.html) portal.
* Using the sample [manifest editor](https://microsoft.github.io/xpoc-framework/sample-portal/xpoc-editor.html) portal.
* Listing the accounts and content in .csv files, and using the sample [conversion tool](https://microsoft.github.io/xpoc-framework/sample-portal/xpoc-csvconverter.html).

Host the created manifest at `<yourwebsite>/xpoc-manifest.json`.

### XPOC resources validation

Inspect a website’s manifest using the sample [manifest viewer](https://microsoft.github.io/xpoc-framework/sample-portal/xpoc-viewer.html) portal.
* Enter the manifest you created, by entering `<yourwebsite>`.
* View another existing manifest, for example `christianpaquin.github.io`.

Verify a XPOC URI attached to a protected account or content item using either the sample [content verifier](https://microsoft.github.io/xpoc-framework/sample-portal/xpoc-verifier.html) portal or the sample browser extension. To install and use the browser extension:
1. Clone or [download](https://github.com/microsoft/xpoc-framework/archive/refs/heads/main.zip) the XPOC framework GitHub project.
2. Install the browser extension in samples/browser-extension ([Edge instructions](https://learn.microsoft.com/en-us/microsoft-edge/extensions-chromium/getting-started/extension-sideloading), [Chrome instructions](https://developer.chrome.com/docs/extensions/mv3/getstarted/development-basics/#load-unpacked))
3. Navigate to an account or content page containing a XPOC URI, right-click on the XPOC URI link, and select “Verify XPOC link” in the context menu. A pop-up will show the result of the validation. Here are sample pages containing XPOC URIs:
* https://www.youtube.com/watch?v=PNn_ex_J-YA
* https://www.youtube.com/@christianpaquinmsr/about
* https://twitter.com/chpaquin

## Contributing
* Provide feedback on the framework by emailing [xpoc@microsoft.com](mailto:xpoc@microsoft.com), participating in the project’s [discussion forum](https://github.com/microsoft/xpoc-framework/discussions) and [wiki](https://github.com/microsoft/xpoc-framework/wiki), opening [issues](https://github.com/microsoft/xpoc-framework/issues), suggesting new questions for the [FAQ](https://microsoft.github.io/xpoc-framework/FAQ.html).
* Add social media and content platforms to the framework; following the [instructions](https://github.com/microsoft/xpoc-framework/blob/main/README.md#contributing-platform-implementations) in the project’s README.
* Implement new manifest editor and resource validator tools. Consider [contributing](https://github.com/microsoft/xpoc-framework#contributing) them to the project.
* Port the library and tools to other languages. Consider [contributing](https://github.com/microsoft/xpoc-framework#contributing) them to the project.