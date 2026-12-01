# Salaheddine Haidarah — Portfolio

A buildless, single-file portfolio for a final-year cybersecurity and cloud engineering student. It uses inline CSS, JavaScript, and an original SVG focus diagram, with no external fonts or runtime dependencies.

## Open locally

Open index.html in a browser. No installation or build step is needed.

For a local HTTP preview, run the following command from this directory:

    python -m http.server 8000 --bind 127.0.0.1

Then open [localhost:8000](http://127.0.0.1:8000).

## Structure

- Fixed desktop sidebar and mobile top navigation.
- Home, Projects, Experience, About, and Contact sections.
- Project filters for All, Security, Cloud, and Software.
- Native expandable case studies, open by default without JavaScript.
- Direct GitHub, LinkedIn, TryHackMe, and email links.

The hero diagram is explicitly conceptual. Case studies describe academic and internship work, with direct source links for the public MLOps and Java projects.

## Case-study links

- #snort-lab — Snort academic lab.
- #academic-labs — alias for the Snort study.
- #aws-hosting — Ubuntu/AWS hosting internship.
- #mlops — Python prediction API demo.
- #distributed-booking — Java booking application.
- #internships — experience timeline.

JavaScript opens a directly linked case study and resets the project filter so the destination stays visible. With JavaScript disabled, case studies remain expanded and native page links still work.

## Hosting

Live at [salaheddinehaidarah.github.io](https://salaheddinehaidarah.github.io/). GitHub Pages publishes the root of the main branch in the salaheddinehaidarah.github.io repository. Committed changes trigger a new deployment.

Update the canonical URL in the HTML if the final address changes.
