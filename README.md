# Newbert — Original College Resource Website

An earlier static version of Newbert focused on college learning resources, subject pages, notes, and small browser tools.

## Code map

- [index.html](<index.html>)
- [script.js](<script.js>)
- [style.css](<style.css>)
- [subject.html](<subject.html>)
- [coding.html](<coding.html>)
- [calculator.html](<calculator.html>)
- [1styearPdf](<1styearPdf>)

## Run locally

~~~sh
git clone https://github.com/Anant23452/newbert.git
cd newbert
python -m http.server 8000
~~~

Open http://localhost:8000. Any static HTTP server is suitable; no npm build is required. If the page loads fonts, images, or libraries from a CDN, those resources need network access.

## Scope and credits

This repository preserves the original campus-resource website. Its pages and links do not establish a working forum, secure account service, live product discounts, or personalised mentoring. The newer placement-focused application is [Newbert2.0](https://github.com/Anant23452/Newbert2.0), with the current [Newbert site](https://www.newbert.in/).

## Next improvement

Audit old resource links, document the origin and permitted use of study materials, and direct visitors to the appropriate current project.

No automated browser or accessibility test suite is included. Check the actual page before making performance or accessibility claims.
