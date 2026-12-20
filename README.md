# cool-stuff.co.uk

The code for a website that features cool stuff you can find on the internet.

For more details, see the blog post
[Finding cool stuff with ChatGPT](https://perlhacks.com/2025/04/finding-cool-stuff-with-chatgpt/).

Written as a demonstration of generating useful(ish) information using
ChatGPT.

## Technology

* Site hosted on [GitHub Pages](https://pages.github.com/)
* Site regenerated each day with
[GitHub Actions](https://github.com/features/actions)
* Site built using [Jekyll](https://jekyllrb.com/)
(using the [Minimal Improvements](https://github.com/davorg/minimal-improvements)
theme, pinned to release `v0.6.1`)
* Code to interact with ChatGPT written in [Perl](https://perl.org/)
(using the [OpenAPI::Client::OpenAI](https://metacpan.org/pod/OpenAPI::Client::OpenAI) library)

## Theme customizations

The site uses the theme's `single` and `archive` layouts without local layout,
include, Sass, or JavaScript overrides. Analytics uses the theme's built-in
Google tag provider.

The home page, archive contents, and custom RSS feed render the site's
`coolstuff` data. These are site-specific templates rather than theme overrides.
The CSS and HTML in `BevFox`, `Cartland`, and `LabourWatch` belong to independent
historical sites and do not customize the Jekyll theme. There are currently no
local theme overrides to fold into Minimal Improvements.

