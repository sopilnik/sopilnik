# Architecture

## Shape
This is the GitHub profile repository of the `sopilnik` account: GitHub shows `README.md` on the profile page. There is
no code, no build, no CI and no deploy. A push to `main` publishes the new text.

## Where a new piece goes
- A project with a public page or public source: a line in the Public work section, its name linked to the page.
- Client work: a line in the Client work section. A project under NDA names no client and ends with *Under NDA.*
- Prices and contact details: on sopilnik.dev, which the Hire me section links to; the README keeps only the
  marketplace profile links.

## Module graph
None: the repository has no source files.

## Security
Nothing in the repository runs: GitHub renders the Markdown, so there is no trust boundary here and no secret. Only
the account owner can write to the repository. `README.md` is the one public entry point, read on the profile page
and in the repository itself. It holds public text about the owner's work and links to public pages, and no personal
data of anyone else.
