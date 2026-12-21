---
layout: default
---

# UWEC Webring 

<img src="./webring-icon.png" alt="UWEC Webring" usemap="#uwecwebring">
<map name="uwecwebring">
  <area shape="rect" coords="0,0,29,31" href="https://uwec.dev/wr-mini.html?back&origin=0" alt="Previous Site">
  <area shape="rect" coords="29,0,59,31" href="https://uwec.dev/webring" alt="UWEC Webring Home">
  <area shape="rect" coords="59,0,88,31" href="https://uwec.dev/wr-mini.html?next&origin=0" alt="Next Site">
</map>

We want to make a web ring for all UWEC students, that would like to participate. If you're not familiar with what a web ring is, you can reference [this Wikipedia page](https://en.wikipedia.org/wiki/Webring). Or if you want the TL;DR, It's a circular linked-list of websites that reference one another. You can see a basic diagram of one below:

![webring diagram](https://upload.wikimedia.org/wikipedia/commons/9/97/Webringwork.png)

## The Current Ring

| Index | Owner | Website | Date Added |
| ----- |-------|---------|------------|
| 0 | UWEC.dev | https://uwec.dev | 12/20/2026 |
| 1 | Reed Graf | https://www.reedgraf.com | 12/20/2026 |
| 2 | Jack Hagen | https://hagen.rip | 12/20/2026 |
| 3 | Silas Eacret | https://silaseacret.com | 12/20/2026 |
| 4 | Aaron Fraser | https://aaronfraser.dev | 12/20/2026 |

## How to Get Your Site Added

Reach out to Reed Over email as he will arrange the addition of your site to the webring. You can email him at: [uwecwebring@reedgraf.com](mailto:uwecwebring@reedgraf.com)

## Development

It's not ideal the way it works but It's great that It works completely statically. The list of sites is stored in an array and based on the URL parameters it sends you to the right site. When making a new version, edit `wr.html` and then run it through [https://htmlminifier.org/](https://htmlminifier.org/) which squashes the javascript and HTML into a smaller disk size. Then, just replace the code in `wr-mini.html` with the newly minified code. This reduces file size by ~35% (with the current ring size as of writing) which helps keep load times a millisecond or two faster.