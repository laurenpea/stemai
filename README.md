# STEMAI, the STEM Accessibility Index

A map of K-12 STEM program locations in the US shown next to demographic data
for the surrounding area. You explore the data and draw your own conclusions.
The site does not rank places and does not claim a cause for why any area has
more or fewer programs.

**Live site: https://laurenpea.github.io/stemai/**

Right now the map includes FIRST Robotics Competition (FRC) and FIRST Tech
Challenge (FTC) teams. Project Lead The Way and other program types are planned
and are not in the map yet.

## Maintenance and contact

- **Last updated:** December 2, 2026
- **Future updates:** the team plans to keep updating the project after the
  course ends, including adding more program types such as Project Lead The
  Way. The data on the site is a snapshot from the build date shown on the
  Methodology page until it is rebuilt.
- **Contact for questions or issues, and course staff contact person:**
  Lauren Peabody, <lmpeabody@ucsd.edu>

## Pages

- **Map** - every program as a marker, with filters for state, median household
  income and program type, plus a popup with the ZIP area demographics. The
  same programs are listed in a table under the map for screen reader and
  keyboard users
- **Research** - summaries of published research on early STEM exposure and
  access, each one linked to its source
- **Context** - the problem, the programs, and the resources that already exist
- **Methodology** - every data source, how the data was cleaned and joined, and
  the limitations

## Running it locally

```
npm install
npm run dev
```

`npm run build` makes the production build in `dist`.

## Rebuilding the data

The site reads static files in `public/data`: `programs.json` and
`cleaningReport.json` for FRC, and `ftcPrograms.json` and `ftcReport.json` for
FTC. All are committed, so the site and CI build without any API keys.

FTC data comes from the FTCScout public API and needs no key:
`npm run data:ftc`.

To rebuild the FRC data:

1. Get a free read API key from
   [The Blue Alliance account page](https://www.thebluealliance.com/account).
2. Make a `.env` file in this folder with one line:
   ```
   TBA_KEY=your_key_here
   ```
3. Run `npm run data:frc` (or `npm run data` to rebuild FRC and FTC).
4. Run `npm run checkdata` to verify the result.

`.env` is in `.gitignore`, so keys are never committed.

Census data comes from the public ACS summary files and needs no key. If you do
have a free [Census API key](https://api.census.gov/data/key_signup.html), add
`CENSUS_KEY=your_key_here` to `.env` and the script will use the faster API
instead.

Downloads are cached in `.cache`, which is also gitignored, so re-running the
script is quick.

## Resources

Every source below is also cited on the site's Methodology, Research or Context
page.

### Data used to build the map

1. The Blue Alliance. *The Blue Alliance API v3*. FRC team list.
   https://www.thebluealliance.com/apidocs/v3
2. FTCScout. *FTCScout public API*. FTC team list.
   https://ftcscout.org/api
3. U.S. Census Bureau. *American Community Survey 5-year estimates*, ZCTA level
   (tables B01003, B19013, B17001, B03002).
   https://www.census.gov/data/developers/data-sets/acs-5year.html
4. U.S. Census Bureau. *Gazetteer files* (ZCTA, place and county subdivision).
   https://www.census.gov/geographies/reference-files/time-series/geo/gazetteer-files.html
5. OpenStreetMap contributors. Base map tiles.
   https://www.openstreetmap.org/copyright

### Research

6. Tai, R. H., Liu, C. Q., Maltese, A. V., & Fan, X. (2006). Planning early for
   careers in science. *Science, 312*, 1143-1144.
   https://doi.org/10.1126/science.1128690
7. Maltese, A. V., & Tai, R. H. (2010). Eyeballs in the fridge: Sources of early
   interest in science. *International Journal of Science Education, 32*(5),
   669-685. https://doi.org/10.1080/09500690902792385
8. Meschede, T., Erickson Warfield, M., Hoover, M., Haque, Z., Zhang, Y.,
   Melchior, A., & Burack, C. (2024). *FIRST Longitudinal Study: 10-year
   cumulative report*. Brandeis University.
   https://www.firstinspires.org/hubfs/web/about/report/first-longitudinal-study-10-year-cumulative-report.pdf
   (summary: https://www.firstinspires.org/about/impact)
9. U.S. Department of Education, Office for Civil Rights. *Civil Rights Data
   Collection, 2020-21*. https://civilrightsdata.ed.gov/
10. Leung, V., Cardichon, J., Scott, C., & Darling-Hammond, L. (2021).
    *Inequitable opportunity to learn: Student access to advanced mathematics
    and science courses*. Learning Policy Institute.
    https://learningpolicyinstitute.org/product/crdc-course-access-report
11. National Science Board. (2023). *Elementary and secondary STEM education*
    (Science and Engineering Indicators 2024, NSB-2023-31).
    https://ncses.nsf.gov/pubs/nsb202331
12. Afterschool Alliance. (2021). *STEM learning in afterschool on the rise, but
    barriers and inequities exist*.
    https://afterschoolalliance.org/documents/AA3PM/AA3PM-STEM-Report-2021.pdf
13. Afterschool Alliance. (2026). *Afterschool STEM takes off*.
    https://afterschoolalliance.org/documents/AA3PM-2025/AA3PM-Afterschool-STEM-Takes-Off-Report-2026.pdf

### Existing tools we compared against

14. FIRST. *Team and event search*. https://www.firstinspires.org/team-event-search
15. The Blue Alliance. https://www.thebluealliance.com/
16. Project Lead The Way. *School Locator*. https://www.pltw.org/school-locator
17. National Center for Education Statistics. https://nces.ed.gov/
18. Urban Institute. *Data catalog*. https://datacatalog.urban.org/

## Limitations

The full list is on the site's Methodology page. In short:

- FIRST team data is self reported by mentors and can be wrong or out of date.
- Every program is placed at a ZIP area or city center, not its exact address.
  FTC teams get the ZIP area nearest their city center, which in a large city
  can be far from the team.
- Only FRC and FTC are included. PLTW and other programs are not.
- ACS numbers are survey estimates with margins of error, largest for small ZIP
  areas, and the margins are not shown.
- The demographics describe the area around a program, not the students in it.
- Only the 50 states and Washington, D.C. are included.
- The data is a snapshot from its build date and is not refreshed
  automatically between updates.
- The map shows data side by side. It cannot tell you why an area has more or
  fewer programs, and a missing marker does not mean no program exists there.

## Deploying

Pushing to `main` runs `.github/workflows/deploy.yml`, which builds the site and
publishes it to GitHub Pages. Pages must be set to build from GitHub Actions in
the repository settings.

## AI use

We used Claude (Anthropic), through Claude Code, to help write and debug the
data scripts and the website code. The AI did not supply any data: every number
on the site is produced by the scripts in `scripts/` from the public sources
listed above. The team chose the question, sources and program types, and
reviewed and tested the code before committing it. The same disclosure is on the site's
footer and Methodology page.

## Accessibility

- Skip link, a page title per route, and focus moves to the page heading on
  navigation so screen readers announce the new page
- Map markers and cluster bubbles have spoken names and are reachable by
  keyboard; focus moves into a popup when it opens and back to the marker
  when it closes
- Every program on the map is also in a paginated data table
- Program types differ by shape as well as color (Okabe-Ito palette)
- Colors are defined in `src/tokens.css`, with the checked contrast ratio
  next to each one
