# Website to Markdown

Convert any web page into clean Markdown, then edit and preview it, all in one static HTML file.

## Features

- **Convert from a URL.** The tool fetches the page directly, then falls back to public CORS proxies if the site blocks cross-origin requests.
- **Convert from pasted HTML.** Paste the page source, or drop an `.html` file onto the input. Add an optional base URL to resolve relative links and images.
- **Clean output.** Navigation, headers, footers, scripts, and hidden elements are removed by default. Headings, lists, tables, code blocks, task lists, blockquotes, and links are preserved.
- **Options.** Toggle nav stripping, image keeping, and link keeping. Changes re-run the last conversion immediately when you convert from pasted HTML.
- **Edit and preview.** Switch between Split, Source, and Preview views. The preview updates as you type.
- **Copy and download.** Copy the Markdown to the clipboard or download it as a `.md` file named after the first heading.
- **Light, dark, and auto themes.** Your choice is remembered between visits.
- **Keyboard shortcuts.** Press `Ctrl`/`⌘` + `Enter` to convert from either tab.
- **No build step, no dependencies.** It is a single `index.html` file. The only external resource is an optional icon script.

## Usage

1. Open `index.html` in a browser. You can also host it on any static host, such as GitHub Pages.
2. Choose **From URL** and paste a page address, then click **Convert URL**. If the fetch fails, open the page, view its source, and switch to **From pasted HTML**.
3. Edit the Markdown in the editor, or check the rendered result in the preview.
4. Click **Copy** or **Download .md**.

### Fetch methods

By default the tool tries a direct request, then these proxies in order:

| Method | Notes |
| --- | --- |
| Auto | Direct request, then proxies. Recommended. |
| Direct | Direct request only. Works only if the site allows cross-origin requests. |
| allorigins.win | Public CORS proxy. |
| corsproxy.io | Public CORS proxy. |
| codetabs.com | Public CORS proxy. |
| r.jina.ai | Returns Markdown directly, without conversion. |

## Limitations

- **Cross-origin restrictions.** Many sites block requests from other origins. Public proxies can be rate-limited or unavailable.
- **JavaScript-rendered pages.** Content that only appears after scripts run is not in the initial HTML. Paste the rendered HTML instead.
- **Privacy.** Public proxies see the URLs you fetch. Do not use them for private or logged-in pages.
- **Conversion is heuristic.** The tool picks the largest `<article>`, `<main>`, or `role="main"` block as the content. Complex layouts may need manual cleanup.

## Privacy

Settings and the last URL are saved in your browser's `localStorage`. Nothing is sent to a server operated by this project. Fetching a URL through a public proxy sends that URL to the proxy provider.

## Development

The app is one file with inline CSS and JavaScript:

- `:root` and `[data-theme]` define the colour tokens.
- `convert()` turns the page's DOM into Markdown.
- `mdToHtml()` renders Markdown for the preview.
- `fetchUrl()` tries each proxy in turn with a 15-second timeout.

To change behaviour, edit `index.html` and reload.

## License

<!-- Add a license here, for example MIT. -->
