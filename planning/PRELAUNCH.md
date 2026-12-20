# Pre-launch review · 20 December 2026

## Before publishing

- Confirm permission for the [portrait](https://www.flickr.com/photos/bejug/55572460658) and [stage photo](https://www.flickr.com/photos/bejug/55572460738). Devoxx Belgium lists both under [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/). The site credits Dimitris Doutsiopoulos and links the source and license. The WebP files preserve the full frames, with CSS framing on the site. Confirm coverage for professional use and presentation or obtain separate permission.
- Check publication rights for the imported Spring articles and illustrations, including five externally hosted Anthropic diagrams. Author credits and canonical links are in place.
- Review eight links that blocked automatic checks. Four are on console.groq.com, three on LinkedIn and one on Towards Deep Learning. The other 422 distinct HTTPS destinations returned 200.
- When authorized, test the Pages workflow in GitHub. All five action references resolved, and the YAML, deployment permissions and main branch trigger were checked locally. No remote is configured. A push to main triggers deployment.

## Verified locally

- Clean strict build, 59 index pages, six primary sections and 36 articles. Publication dates match the source, listings are newest first and the sample draft is removed.
- All rendered local link and asset targets checked, including article fragments. Each page has one H1 and one canonical link. The six main sections have distinct descriptions.
- Sitemap XML lists 59 valid destinations. The RSS XML contains the latest 20 articles in date order with matching publication dates.
- All 59 static layouts fit a 390 px viewport in Chrome. Images have text alternatives. These checks do not replace manual keyboard and screen reader testing.
- Reviewed the professional profile against [Spring](https://spring.io/team/tzolov), [Sessionize](https://sessionize.com/tzolov/), [GOTO](https://gotopia.tech/experts/1817/christian-tzolov) and local project histories.

## Follow-up

- Zensical includes the 36 republished URLs in the sitemap while the pages point to their Spring originals as canonical. Consider filtering these entries if the generator adds a native option.
- Imported articles share the site description. Prefer individual summaries for new writing.
- The RSS generator emits a display name in the managingEditor field. Review feed compatibility before submitting to external directories.
