<h1><img src="icon.png" width="72" height="72" align="absmiddle" alt=""> Lampbean for LazyCat</h1>

[简体中文](README.md)

Keep your ebooks on your LazyCat server and read them in a browser, on a phone or on your desktop. Lampbean includes a bookshelf with interchangeable finishes, folders, categories, bookmarks, highlights and notes. Each account has its own books and reading positions. [Upstream project](https://github.com/ca-x/Lampbean)

![Lampbean bookshelf in a desktop browser](screenshots/desktop-shelf.png)

New libraries start with an empty shelf. The three books in the screenshots, including *On Keeping Field Notes*, were imported manually.

## Install and sign in

Download `community.lazycat.app.lampbean-v<version>.lpk` from [GitHub Releases](https://github.com/lazycat-contrib/lampbean-lzcapp/releases/latest) and open it with your LazyCat client. The package runs on x86-64 servers with LazyCat OS 1.6.0 or later and includes the complete server image.

1. Set the initial administrator username and password together at deployment, or leave both blank and create the administrator in the first-run wizard from your LazyCat launcher. A password must contain 8–1024 UTF-8 bytes.
2. An initialized library opens its sign-in page. Deployment credentials apply only when creating the first account. Administrators can create members or issue single-use invitations from Administration.
3. Select **Import** on the bookshelf to choose ebooks from your computer or LazyCat Drive. Select the same file to resume an interrupted large upload. The notebook links annotations to their source and can export an illustrated quotation as a PNG.

## Connect an MCP client

Open **Settings → MCP** to create an access token. Set the client’s URL to your library’s HTTPS origin followed by `/mcp` and supply the token in its Bearer header. Lampbean authenticates each request and reads the issuing account’s library, notes and statistics. [Configuration example](https://github.com/ca-x/Lampbean/blob/main/docs/mcp.md#connect-an-mcp-client)

## Connect a cloud shelf

Enable a provider in Settings → Plugins and add a WebDAV, S3 or other storage connection. Choose a book on the remote shelf and a destination folder in your account. You can download it again, see when the local copy is trashed or restored, and clear the download history independently.

## Read across devices

Phones use bottom navigation. Tablets show a library sidebar. To connect a Lampbean desktop or mobile app, first sign in to the LazyCat client on that device to join the server's virtual network. Open **Settings → Connections** on the server and scan the library QR code from the client, or enter the HTTPS address from the launcher. Sign in with your Lampbean account. The Connections page lists your clients and lets you disconnect them individually. The native clients also support standalone local libraries. [Download the clients](https://github.com/ca-x/Lampbean/releases/latest)

![The same book open in a phone and tablet browser](screenshots/mobile-reader.png)

## Notes and typefaces

Tap an underline or its margin marker to change the color or stroke, select the original passage, add a thought, or remove the mark. The notebook list shows a color swatch above the plain quotation. The timeline groups entries by their last edit date. Upload and preview typefaces in **Settings → Fonts** and return to the open book from font management.

![The notebook list on a phone and a quotation card on a tablet](screenshots/mobile-notebook.png)

## Data and access

In **Settings → Library**, restore a book, delete it permanently, or review the number of books and empty the trash. **Settings → About** lists the installed version, release notes, and desktop and mobile downloads.

The SQLite database, source books, parsed content, custom fonts and annotations live under `/lzcapp/var`, mounted as `/data` for UID/GID `10001:10001`. Stop the app and back up this entire directory to move your library.

The first account and invitation registration require a LazyCat gateway session. Native apps use Lampbean authentication to access books. The LazyCat Drive picker operates with the signed-in LazyCat user's permissions. Readers can also import files directly from their own device.

## Build and publish

With LazyCat CLI 2.x, Docker and Buildx installed, create the `dist` directory and run `lzc-cli project release -o dist/lampbean.lpk`. The [runtime Dockerfile](runtime/Dockerfile) pins the upstream image digest.

GitHub Actions checks `ghcr.io/ca-x/lampbean` for stable `X.Y.Z` releases every six hours. Run it manually on `main` for an immediate check; select `dry_run` for a preview. An update keeps `package.yml` and the target-platform digest in `runtime/Dockerfile` in sync while preserving offline installation. A manual tag must match the package and embedded image versions on that commit.

If an official review is pending, the workflow proceeds only when the stable image version is strictly newer. It checks the verified LPK version again before uploading to avoid duplicate submissions.

The workflow builds a linux/amd64 LPK v2 and publishes a versioned asset to GitHub Releases. The workflow sends the verified Release URL and SHA-256 to the MiaoMiao community store and submits the same package with desktop and mobile screenshots to the official LazyCat store for review.

Set organization or repository Actions Secrets `LZC_API_TOKEN`, `APPSTORE_URL` and `APPSTORE_TOKEN`. Grouped community catalogs can also use `PRIVATE_STORE_GROUP_CODES`. [Release workflow](.github/workflows/lazycat.yml)
