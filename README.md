# rollbar-cli

The Rollbar CLI provides easy command line access to Rollbar's API features,
starting with source map uploads and notifying deploys.

![build](https://github.com/rollbar/rollbar-cli/workflows/Node.js%20CI/badge.svg)

Note: The official Rollbar CLI supports source map uploads and deployments, but it does not cover the full set of API-driven workflows some teams want. If you are looking for a CLI that wraps the Rollbar REST API, check out these community-maintained projects:
<ull>
  <li><a href="https://github.com/davebarnwell/rollbar-cli">https://github.com/davebarnwell/rollbar-cli</a></li>
  <li><a href="https://github.com/delexw/rollbar-cli">https://github.com/delexw/rollbar-cli</a></li>
</ul>
<br />
These tools are community-maintained (not officially supported by Rollbar). We are linking them because they are actively maintained and have been helpful for customers.

## Install

```
npm install -g rollbar-cli
```

## Usage and Reference
Currently upload-sourcemaps, notify-deploy and token-public-id commands are supported.

### upload-sourcemaps
Upload source maps for a build directory (scanned recursively), a single bundle file, or a
single source map file.

```
rollbar-cli upload-sourcemaps <path> [options]

upload sourcemaps

Options:
  --version       Show version number                                  [boolean]
  -v, --verbose   Verbose status output                                [boolean]
  -q, --quiet     Silent status output                                 [boolean]
  --help          Show help                                            [boolean]
  --access-token  Access token for the Rollbar API           [string] [required]
  --url-prefix    Base part of the stack trace URLs          [string] [required]
  --code-version  Code version string must match value in the Rollbar item
                                                             [string] [required]
  --bundle-name   Bundle the map is for, when <path> is a single map not named
                  <bundle>.map, e.g. main.jsbundle                      [string]
  --next          Next version. Zip all the source map files and upload as one
                  file                                                 [boolean]
  -D, --dry-run   Scan and validate source maps without uploading      [boolean]
```

Some of these options are required and must be specified for a successful upload.

`path`: Absolute or relative path to a build directory, a single bundle file, or a
single source map file. The directory is scanned recursively for `.js`, `.jsbundle` and `.bundle`
files, and each file's map is found through the `sourceMappingURL` directive on its last
non-blank line. React Native
bundles (`.jsbundle`, `.bundle`) without a directive, such as Hermes bytecode, use the
`<bundle>.map` file next to them. A `.map` file is uploaded for the bundle it is named after,
so `main.jsbundle.map` is uploaded for `main.jsbundle`. A source map with any other name, such
as `sourcemap.ios.js`, needs `--bundle-name`. React Native bundles are uploaded under
the bundle name alone, even when they are found in a subdirectory of `path`.

`--access-token`: The Rollbar API `post_server_item` token.

`--url-prefix`: The base portion of the URL to be concatenated with the js filenames
discovered while scanning `path`. The Rollbar backend uses this to match stack frame locations
and it must exactly match the URLs in the error stack frames. See `minified_url` at
[Source Maps](https://docs.rollbar.com/docs/source-maps) for more information.

`--code-version`: The code version string must match the string passed in the Rollbar
error payload, which is usually set in the config options for Rollbar.js.
See [Source Maps](https://docs.rollbar.com/docs/source-maps) for more information.

`--bundle-name`: The bundle a single source map file is for, such as `main.jsbundle`. The map is
uploaded for `<url-prefix><bundle-name>`. Required when `path` is a source map whose name doesn't
end in `<bundle>.map`; only valid when `path` is a single file.

`--next`: This is an optional parameter triggering next version. When specified, all source map files
are compressed and uploaded as one zip file directly. Each map is uploaded for the same URL as
without `--next`.

Example:
```
rollbar-cli upload-sourcemaps ./dist --access-token 638d... --url-prefix 'http://example.com/' --code-version 123.456
```
or
```
rollbar-cli upload-sourcemaps ./dist --access-token 638d... --url-prefix 'http://example.com/' --code-version 123.456 --next
```

#### React Native

Rollbar's React Native SDK reports stack frames as `http://reactnativehost/<bundle name>`,
so use `http://reactnativehost/` as the `--url-prefix`, and either name the map after the bundle
(`main.jsbundle.map` on iOS, `index.android.bundle.map` on Android) or pass `--bundle-name`.
For a map generated as in [Rollbar's React Native docs](https://docs.rollbar.com/docs/react-native),
with `react-native bundle --bundle-output ios/main.jsbundle --sourcemap-output sourcemap.ios.js`:

```
rollbar-cli upload-sourcemaps sourcemap.ios.js --bundle-name main.jsbundle --access-token 638d... --url-prefix 'http://reactnativehost/' --code-version 1.2.3
```
On Android, `--sourcemap-output sourcemap.android.js` goes with `--bundle-name index.android.bundle`.

The bundle is uploaded as `http://reactnativehost/<bundle name>` whichever directory it is
found in, so prefer pointing `path` at one bundle or map: a whole build folder can hold several
copies of the same bundle, and the CLI warns when more than one map would upload under the
same name. `--next` uploads React Native maps under the same names. Pointing `path` at the map
file directly also works for Hermes builds:

```
rollbar-cli upload-sourcemaps android/app/build/generated/sourcemaps/react/release/index.android.bundle.map --access-token 638d... --url-prefix 'http://reactnativehost/' --code-version 1.2.3
```
or at a bundle produced by `react-native bundle --bundle-output build/main.jsbundle --sourcemap-output build/main.jsbundle.map`:
```
rollbar-cli upload-sourcemaps build/main.jsbundle --access-token 638d... --url-prefix 'http://reactnativehost/' --code-version 1.2.3
```

### notify-deploy
Notify deploy to Rollbar.

```
rollbar-cli notify-deploy [options]

Notify deploy to Rollbar

Options:
  --version           Show version number                              [boolean]
  -v, --verbose       Verbose status output                            [boolean]
  -q, --quiet         Silent status output                             [boolean]
  --help              Show help                                        [boolean]
  --access-token      Use a post server item access token for the Rollbar API
                                                             [string] [required]
  --code-version      Code version or Git SHA of revision being deployed
                                                             [string] [required]
  --deploy-id         ID of the deploy to update                        [string]
  --environment       Environment to which the revision was deployed such as
                      production                             [string] [required]
  --status            Status of the deploy - started, succeeded (default),
                      failed, or timed_out                              [string]
  --rollbar-username  Rollbar username of person who deployed           [string]
  --local-username    Local username of person who deployed             [string]
  --comment           Additional text to include with the deploy        [string]
```

Example:
```
rollbar-cli notify-deploy --access-token 1234 --code-version 1.0.1 --environment production --rollbar-username foobar --status succeeded --local-username foo_bar --comment 'Deploy Test'
```

Output on success:
```
         { deploy_id: 12345678 }
         Deploy successful
```

### token-public-id
Print the public ID of a Rollbar access token. The public ID names a token without giving it away, so it's safe to put in a ticket, a log or a chat.

```
rollbar-cli token-public-id

Print the public ID of a Rollbar access token

Options:
  --version      Show version number                                   [boolean]
  -v, --verbose  Verbose status output                                 [boolean]
  -q, --quiet    Silent status output                                  [boolean]
  -h, --help     Show help                                             [boolean]
```

The token is a secret, so it isn't taken as an argument, which would leave it in your shell history. Instead, the command reads it from stdin when stdin is piped or redirected, or else prompts for it without echoing what you type. Nothing is sent over the network.

Examples:
```
rollbar-cli token-public-id                    # prompt for the token
rollbar-cli token-public-id < token.txt        # read it from a file
pbpaste | rollbar-cli token-public-id          # read it from the clipboard (macOS)
echo "$ROLLBAR_TOKEN" | rollbar-cli token-public-id
```

Don't `echo` the token itself into the command: that puts it in your shell history too.

The public ID is printed alone on stdout, so it can be captured with `$(...)`. Warnings and errors go to stderr. `--verbose` also prints the token's type, and `--quiet` leaves out warnings and the type but not errors. It works for every kind of token: legacy and v1 tokens have 32 hexadecimal characters, and v2 tokens have 96. Rollbar labels a 32-character token either legacy or v1, and the token alone doesn't say which, so its type is printed as `legacy or v1`.

When the input isn't a valid token, the error says what's wrong with it, such as its length and the position of each character that isn't hexadecimal (a quote, a space, a zero-width space, and so on), without repeating the token. The command warns, but still prints the public ID, when the token has uppercase letters or whitespace around it, since Rollbar may reject a token configured that way.

Any argument other than the global options (and `--color` or `--no-color`) is refused before the token is read. When something on the command line looks like a token, the error suggests rotating it, since it may now be in your shell history.

## Release History & Changelog

See our [Releases](https://github.com/rollbar/rollbar-cli/releases) page for a list of all releases, including changes.

## Help / Support

If you run into any issues, please email us at [support@rollbar.com](mailto:support@rollbar.com).

For bug reports, please [open an issue on GitHub](https://github.com/rollbar/rollbar-cli/issues/new).

## Developing

To set up a development environment, you'll need Node.js and npm.

1. Install dependencies
`npm install`

2. Link the rollbar-cli command to the local repo
`npm link`

3. Run the tests
`npm test`

## Contributing

1. [Fork it](https://github.com/rollbar/rollbar-cli).
2. Create your feature branch (`git checkout -b my-new-feature`).
3. Commit your changes (`git commit -am 'Added some feature'`).
4. Push to the branch (`git push origin my-new-feature`).
5. Create a new Pull Request.

## License

rollbar-cli is free software released under the MIT License. See LICENSE for details.
