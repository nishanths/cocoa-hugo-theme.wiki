This page is not up to date. See commits on `master` and [Releases](https://github.com/nishanths/cocoa-hugo-theme/releases) instead. 

> master

- Introductory text in site header, configurable in `config.toml` ([#49](https://github.com/nishanths/cocoa-hugo-theme/pull/49)):

    ```
    [params]
    selfIntro = "Hi, this is my introduction"
    ```

> v0.4.0

- Add highlight.js [#12](https://github.com/nishanths/cocoa-hugo-theme/pull/12)
- Add Gravatar and static image support [#25](https://github.com/nishanths/cocoa-hugo-theme/pull/25), [#26](https://github.com/nishanths/cocoa-hugo-theme/pull/26)
- Don't send Referrer header on links [#39](https://github.com/nishanths/cocoa-hugo-theme/pull/39)
- Lowercase `config.toml` params (for hugo 0.18 compatibility) [#24](https://github.com/nishanths/cocoa-hugo-theme/pull/24)
- Update `_default/single.html` to be same as `fixed/single.html` [#36](https://github.com/nishanths/cocoa-hugo-theme/pull/36)
- Add RSS feed and icon [#16](https://github.com/nishanths/cocoa-hugo-theme/pull/16)
- Fix cache buster [#32](https://github.com/nishanths/cocoa-hugo-theme/issues/32)
- Use [built-in google analytics](https://gohugo.io/extras/analytics/)
    - `gatracker` field in `config.toml` is **deprecated** (use `googleAnalytics` instead)
- Replace ionicons with optimized SVGs [#47](https://github.com/nishanths/cocoa-hugo-theme/issues/47)

> v0.3.0

- Change color from orange to blue; improve colors elsewhere
- Change `div.section` to `section`
- Rename  `posts` directory to `blog`
- Add ability to specify extra CSS files in `config.toml`
- Removed `WebFontsFile` feature from `config.toml`
- Remove the initials displayed on top right of single post pages
- Update example site

> v0.2.0

* Added Disqus support. To enable Disqus, add `disqusshortname = "XYZ"` to `config.toml`. More details: <http://gohugo.io/extras/comments/>.
* In the posts list, replaced date with bullets at smaller screen widths.

> v0.1.0

* Initial release