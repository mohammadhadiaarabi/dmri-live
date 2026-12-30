# dMRI Live

New papers, preprints and software for diffusion MRI, tractography and connectomes, read live from open sources.

**Website:** https://mohammadhadiaarabi.github.io/dmri-live/

It is one web page (`index.html`) with no server behind it: your browser reads the sources directly each time you open it,
and again every 10 minutes while it is open. There are no accounts and no tracking. Your topics and saved items stay in
your own browser.

## Sources

| In the page | Read from | What |
|---|---|---|
| Papers (Europe PMC) | [Europe PMC](https://europepmc.org/) REST API, source MED | journal papers (PubMed and others) |
| Preprints (Europe PMC) | Europe PMC, source PPR | preprints, for example bioRxiv and medRxiv |
| arXiv | [DataCite](https://datacite.org/) REST API, client `arxiv.content` | arXiv preprints |
| brxiv | [brxiv](https://brxiv.org/) API | every new preprint there |
| GitHub projects | GitHub search API | new or recently updated repositories about the chosen topics |
| GitHub versions | GitHub releases API | the newest release of a fixed list of diffusion MRI tools |

Preprints are not peer reviewed. Software is listed as found, not tested. Without a GitHub account, GitHub allows about
60 requests an hour from one computer, so the versions are read at most once an hour.

Google Scholar does not let other pages read its results; the page only opens a Scholar search with your topics.

## Related

[dmriplat](https://github.com/mohammadhadiaarabi/dmriplat): diffusion MRI in your browser, from raw scan to tracts and connectomes.

## Licence

[PolyForm Noncommercial License 1.0.0](LICENSE.md), the same as dmriplat.
