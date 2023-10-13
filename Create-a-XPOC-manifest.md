If you are a content creator, the first step you need to take is to create your XPOC manifest. Most people and organizations will only list their external platform accounts (e.g., YouTube channel, Facebook account, X/Twitter page), similarly to how they link these on their website.

To get started:
1. Collect a list of accounts you want to add, noting the platform name, account name and account URL. Consult the [platform guidelines](https://microsoft.github.io/xpoc-framework/platforms.html) to see the recommended format for popular platforms.
1. Create a XPOC manifest JSON file named `xpoc-manifest.json` listing your (or your organization's) name, website URL, and accounts. A few options are available for this:
   * Create a JSON file manually (see the [specification](https://microsoft.github.io/xpoc-framework/xpoc-specification.html) for the file format; see [my own manifest](https://christianpaquin.github.io/xpoc-manifest.json) as an example);
   * Use an editor tool, such as our sample [XPOC manifest editor](https://microsoft.github.io/xpoc-framework/sample-portal/xpoc-editor.html); or
   * Create the list in a spreadsheet, save it as a comma-separated-value file (.csv), a convert it to a XPOC manifest using a conversion tool, such as our [CSV converter](https://microsoft.github.io/xpoc-framework/sample-portal/xpoc-csvconverter.html).
1. Make the manifest file `xpoc-manifest.json` available in the root directory of your website.

Additionally, you can add specific content items to your manifest for things that you authored, collaborated on, authorized but that are made available on a platform account you do not control. You can use the same tools as above to add this content to your manifest, noting the hosting platform and account names, the content URL, and optionally a content description, unique identifier, and timestamp.

See a [demo video](https://www.youtube.com/watch?v=OVyOKU8qfQM) of these tools.