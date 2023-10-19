Accounts and content from any platforms can be added to XPOC manifest. The reference library and sample tools can however provide a better handling if the platform is known; they can create canonical version of URLs in manifest editing and resource validation to determine if two resources with different URL variations indeed refer to the same resource.

To [contribute](https://github.com/microsoft/xpoc-framework#contributing) a platform to the library, submit a PR with the following changes. If you need help, open an [issue](https://github.com/microsoft/xpoc-framework/issues).

## Required information

To add a platform, you'll need to know:

* The platform name. Pay attention to the capitalization, to match how the platform displays it.
* Account URL forms. What is the canonical representation of an account URL? Does the platform add a trailing `/`? Does it add or remove a `www.` subdomain?
* Content URL forms. If the platform supports content posting, the same considerations as for account URLs apply to content ones: canonical form, default subdomain, ending character. What types of content are supported (posts, pictures, videos, etc.)? Are there special query parameters that should be set or ignored?

## Edit the platform guidelines

Add the platform to the [guideline document](https://github.com/microsoft/xpoc-framework/blob/main/doc/platforms.md): create the platform entry at the right location (they are listed in alphabetical order), describing how account and content (if supported) information are referenced.

## Update the library

Add a class in the [lib/src/platform.ts](https://github.com/microsoft/xpoc-framework/blob/main/lib/src/platform.ts) file that extends the base `Platform` class. In many cases, the base class implementation provides everything you need; you'll only need to define a constructor for the new platform. If the account and content URLs have different or special forms, then some functions will need to be overridden in your implementation. The base class implementation uses these regular expression capture groups and replacement strings in account and content URL parsing and canonicalization:

| Property | Replacement string | Regexp capture group |
| ------------- | ------------- | ------------- |
| account name | `${ACCOUNT_STR}` | `<accountName>` |
| account type | `${ACCOUNT_TYPE_STR}` | `<accountType>` |
| platform unique identifier | `${PUID_STR}` | `<puid>` |
| content type | `${CONTENT_TYPE_STR}` | `<type>` |
| content title | `${CONTENT_TITLE_STR}` | `<title>` |


1. Define a constructor with the following parameters:
    * `displayName`: the display name (following the platform capitilization).
    * `canonicalHostname`: the canonical host name starting with `https`. Does the platform use a subdomain (e.g., `www`)?
    * `accountUrlTemplate`: the template for account URLs, following the hostname and a `/`, using the replacement strings from the table above corresponding to captured groups defined in the `accountRegexStringSuffix` parameter.
    * `contentUrlTemplate`: the template for content URLs, following the hostname and a `/`, using the replacement strings from the table above corresponding to captured groups defined in the `contentRegexStringSuffix` parameter.
    * `canFetchAccountData`: indicates if the implementation can fetch account URLs (`true` for public resources, `false` otherwise).
    * `canFetchContentData`: indicates if the implementation can fetch content URLs (`true` for public resources, `false` otherwise).
    * `regexHostnameString`: a regular expression to parse the platform's hostname URL (include valid subdomains, domain aliases, etc.)
    * `accountRegexStringSuffix`: a regular expression to parse platform account URLs when appended to the `regexHostnameString`, using the capture groups from the table above corresponding to the replace strings defined in the `accountUrlTemplate`.
    * `contentRegexStringSuffix`: a regular expression to parse platform content URLs when appended to the `regexHostnameString`, using the capture groups from the table above corresponding to the replace strings defined in the `contentUrlTemplate`.
2. Optionally override `canonicalizeAccountName`. If the platform has a `@` in front of account names, it is recommended not to put the `@` in the XPOC manifest; you can set `canonicalizeAccountName = trimAndRemoveAtPrefix;` in the class implementation. 
3. Optionally override the `filterType` function to either return the default content type, or to return the right `ContentType` value for the parsed `<type>` captured group.
4. Override `getAccountData` if `canFetchAccountData` is set to `true`.
5. Override `getContentData` if `canFetchContentData` is set to `true`.

Finally, add the class to the `Platforms` object's `platforms` array.

## Update the tests

Update the following files in `lib`:
* [src/platform.test.ts](https://github.com/microsoft/xpoc-framework/blob/main/lib/src/platform.test.ts): add the platform to the import statement and add platform test data to the `platformTestDataArray` array and the platform operations tests.
* [testdata/testmanifest.json](https://github.com/microsoft/xpoc-framework/blob/main/lib/testdata/testmanifest.json): add a test platform account and content object in the respective array.
* [src/manifest.test.ts](https://github.com/microsoft/xpoc-framework/blob/main/lib/src/manifest.test.ts): update the "load manifest from file" test reflecting the changes to the `testmanifest.json` (expected number of accounts and content items).

## Update the samples

Create or update the following files in `samples/client-side-html/public/`:
* `img/<platform>-logo.svg`: add a 48px by 48px SVG logo for the platform. 
* [xpoc-editor.html](https://github.com/microsoft/xpoc-framework/blob/main/samples/client-side-html/public/xpoc-editor.html): add the platform to the `supportedPlatforms` array.
* [xpoc-ez-creator.html](https://github.com/microsoft/xpoc-framework/blob/main/samples/client-side-html/public/xpoc-ez-creator.html): add an object to the `platforms` array, containing the following properties:
    * `show`: set to `false` (`true` is for the most-popular platforms already supported by the tool).
    * `displayName`: the platform display name, can contain spaces.
    * `name`: the platform name, cannot contain spaces.
    * `url`: the platform account URL template with the `${accountReplaceString}` replacement string.
    * `logo`: the platform logo path: `img/<platform>-logo.svg` 