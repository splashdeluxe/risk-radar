# Security

## How Risk Radar handles data

Risk Radar is a static, single-file page. It has no backend, no
account system and no analytics, and the file makes no network calls:
the risks you type in exist only in the page's memory, and a reload
resets everything to the built-in demo set. Nothing is uploaded,
stored, or shared by the app itself.

That design is the security model: treat anything you type as visible
to whoever can see your screen, and do not paste credentials or
secrets into risk descriptions — not because the app sends them
anywhere, but because screenshots and shared screens travel.

## Reporting a problem

If you find a way to make the page do something it should not (script
injection through a risk field, for example), open a GitHub issue on
this repository with the steps to reproduce. There is no private
security contact; the repo is small and issues are read.
