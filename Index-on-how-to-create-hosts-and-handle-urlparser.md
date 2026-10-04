E2iPlayer contains a lot of hosts, and the sites behind them change every day: some die, some move to a new domain or get a new layout, and new interesting sites appear.

One person can't keep up with all of them. That is why it matters that users don't only report what is broken, but also try to fix a host or add a new one. These pages show how a host is built, how the urlparser turns hoster links into streams, and which features a host is expected to support today.

You need some Python and the basics of git (fork, branch, pull request). Everything else is explained here.

## Reading order

1. [Adding a new host in E2iplayer](https://github.com/oe-mirrors/e2iplayer/wiki/Adding-a-new-host-in-E2iplayer) - the files of a host, the HelloWorld example, how to test on the box
2. [A more complex example of host: building item lists from HTML](https://github.com/oe-mirrors/e2iplayer/wiki/A-more-complex-example-of-host-:-building-item-lists-from-HTML) - the template host step by step: menus, lists, series, links
3. [Host standard: watched flag, favourites, downloads, names, paging, INFO](https://github.com/oe-mirrors/e2iplayer/wiki/Host-standard-features) - what every new host should support, with a checklist
4. [Building a search function](https://github.com/oe-mirrors/e2iplayer/wiki/Building-a-search-function)
5. [Other example of host: config options, cookies, cloudflare protection and captchas](https://github.com/oe-mirrors/e2iplayer/wiki/Other-example-of-host:-config-options,-cookies,-cloudflare-protection-and-captchas)
6. [Understanding Urlparser](https://github.com/oe-mirrors/e2iplayer/wiki/Understanding-Urlparser) - how hoster links become streams, adding a hoster
7. [Another new server in urlparser: typical strategies](https://github.com/oe-mirrors/e2iplayer/wiki/Another-new-server-in-urlparser:-typical-strategies) - escaped strings, packed JavaScript, running JavaScript

## Templates

The files for these pages are in the repository folder 🔗[Wiki-Files](https://github.com/oe-mirrors/e2iplayer/tree/python3/Wiki-Files):

* 🔗[hostTemplate.py](https://github.com/oe-mirrors/e2iplayer/blob/python3/Wiki-Files/hostTemplate.py) - a complete movie/series host with everything from the host standard. Start new hosts from this file.
* 🔗[hosthelloworld.zip](https://github.com/oe-mirrors/e2iplayer/raw/refs/heads/python3/Wiki-Files/hosthelloworld.zip) - the smallest possible host with its icons, to see how a host is installed and loaded.

## Before you start

* Check whether the site is already covered by a host (also under another name or in another group) - fixing a host is better than adding a second one.
* Check that the hosters the site uses are known to the urlparser (`IPTVPlayer/libs/urlparser.py`, dict `hostMap`). A site whose videos are only on unsupported hosters needs a hoster resolver first.
* Read [CONTRIBUTING.md](https://github.com/oe-mirrors/e2iplayer/blob/python3/CONTRIBUTING.md) - it includes the rules for AI-assisted code.

Questions and help: [oATV forum thread](https://www.opena.tv/viewtopic.php?t=42312) or an [issue](https://github.com/oe-mirrors/e2iplayer/issues).

---

Based on the original text by [Maxbambi](https://gitlab.com/maxbambi/e2iplayer/-/wikis/home), thank you!

> [!TIP]
> Writing wiki pages: [basic writing and formatting syntax](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax) · [emoji cheat sheet](https://github.com/ikatyang/emoji-cheat-sheet/blob/github-actions-auto-update/README.md)
