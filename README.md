# dMRI Live

New papers, preprints and software for diffusion MRI, tractography and connectomes, read live from open sources.

**Website:** https://mohammadhadiaarabi.github.io/dmri-live/

It is one web page (`index.html`) with no server behind it: your browser reads the sources directly each time you open it,
and again every 10 minutes while it is open. There are no accounts and no tracking. Your topics and saved items stay in
your own browser.

## Sources

| In the page | Read from | What |
|---|---|---|
| Journals | [Crossref](https://www.crossref.org/) REST API; abstracts also from Europe PMC | every new paper in Imaging Neuroscience, NeuroImage, NeuroImage: Clinical, Human Brain Mapping, Magnetic Resonance in Medicine, Network Neuroscience, Brain Structure and Function and Medical Image Analysis |
| PubMed papers | [Europe PMC](https://europepmc.org/) REST API, source MED | journal papers (PubMed and others) |
| bioRxiv | [api.biorxiv.org](https://api.biorxiv.org/) for the last 7 days (neuroscience, bioinformatics, bioengineering); older ones through Europe PMC | new bioRxiv preprints (first versions) on the chosen topics |
| medRxiv | api.biorxiv.org for the last 7 days; older ones through Europe PMC | new medRxiv preprints (first versions) on the chosen topics |
| arXiv | [DataCite](https://datacite.org/) REST API, client `arxiv.content` | arXiv preprints |
| brxiv | [brxiv](https://brxiv.org/) API | every new preprint there |
| Other preprints | Europe PMC, source PPR, without bioRxiv and medRxiv | preprints from other servers |
| GitHub projects | GitHub search API | new or recently updated repositories about the chosen topics |
| GitHub versions | GitHub API, `releases/latest` of each tool | the current release of a fixed list of diffusion MRI tools (test builds are not listed) |

bioRxiv and medRxiv are read directly because Europe PMC can be more than a week behind them. Their API cannot search by
word, so the page reads all new preprints of the last 7 days and keeps those on your topics.

Preprints are not peer reviewed. Software is listed as found, not tested. Without a GitHub account, GitHub allows about
60 requests an hour from one computer, so the versions are read at most once an hour.

Google Scholar does not let other pages read its results; the page only opens a Scholar search with your topics.

## Related

[dmriplat](https://github.com/mohammadhadiaarabi/dmriplat): diffusion MRI in your browser, from raw scan to tracts and connectomes.

## Licence

[PolyForm Noncommercial License 1.0.0](LICENSE.md), the same as dmriplat.
