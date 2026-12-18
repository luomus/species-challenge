# 100 Species Challenge Web App

[![Build Status](https://github.com/luomus/species-challenge/actions/workflows/docker-publish.yml/badge.svg)](https://github.com/luomus/species-challenge/actions)
[![Python Version](https://img.shields.io/badge/python-3.9+-blue.svg)](https://www.python.org/downloads/)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Deployment](https://img.shields.io/badge/deploy-Rahti_2_OpenShift-red.svg)](https://100lajia.luomus.fi)
[![Database](https://img.shields.io/badge/database-MariaDB-blue.svg)](https://mariadb.org/)
[![Testing](https://img.shields.io/badge/testing-Playwright-green.svg)](https://playwright.dev)

This 100 Species Challenge web app is designed to facilitate wildlife observation challenges, specifically focused on observing 100 species. These challenges, open to the general public, encourage participants to observe and document 100 different species of plants, fungi, or insects over the course of a year.

The app allows administrators to create and manage multiple challenges, with different species lists and timespans. Users can participate in one or more challenges simultaneously. Participants can enter their name/nickname, location, and observed species with dates. The app tracks progress, showing who has completed the challenge, along with an aggregated list of all observed species. Users can also compare their personal observations against the total species recorded in each challenge.

The app is built using Python/Flask and minimal vanilla Javascript, with MariaDB as the database. It is designed to run on the Rahti 2 OpenShift environment provided by CSC. User authentication is handled through the FinBIF Laji-auth service (Laji.fi). E2E testing is done with Playwright.

The live production app is available at https://100lajia.luomus.fi

The 100 Species Challenge (Sata lajia -haaste) project is funded by [Kone Foundation, 2023](https://koneensaatio.fi/en/grants-and-residencies/sata-lajia-haaste-2/). 

![alt text](./app/static/screencapture.png)

## Development setup

### Prerequisites

- Docker and Docker Compose
- Git
- Access to FinBIF Laji-auth service

### Setup

- Clone this repository `git clone ...`
- Switch to dev branch `git checkout dev`
- Optionally change development database password to `docker-entrypoint-initdb.d/init_db.sql`
- Set up environment variables:
   - Copy `.env.example` to `.env` and configure variables
   - Copy `playwright.example.env` to `playwright.env` for testing
- Build Docker image `docker build -t species-challenge:latest .`
- Startup `docker compose up; docker compose down;`
- Initialize database:
    - Access phpMyAdmin at http://localhost:8080
    - Import `./sql/species_challenge_dev.sql`

The application will be visible http://localhost:8081

## Running tests

- Set database contents using `./sql/species_challenge_dev.sql`
- Run the app
- Login to playwright container with `docker exec -ti species-challenge-playwright-1 bash`
- Run tests with `python -m pytest -v -s`. The `-s` option enables print outputs.

### Dealing with test issues:

- Check that the challengers contain exactly the strings that are being tested for. Using the provided SQL file ensures this.
- If tests fail with `page.goto("http://web:8081/login?token=nonrealtoken")`, restart the Docker containers and try again.
- If tests fail with `TypeError: can only concatenate str (not "NoneType") to str` check that playwright.env contains working username & password for production Laji.fi.

## Updating dependencies

Dependencies are pinned to exact versions with SHA-256 hashes, and the Dockerfiles install them with `pip install --require-hashes`, so a tampered or unexpected package fails the build. Don't edit `requirements.txt` by hand; it is generated.

| Edit this | Generates | Used by |
|---|---|---|
| `requirements.in` | `requirements.txt` | `Dockerfile`, `Dockerfile.rahti` |
| `tests-playwright/requirements.in` | `tests-playwright/requirements.txt` | `Dockerfile.playwright` |

To add, remove or upgrade a package (requires `uv`):

1. Check for new versions at https://pypi.org, and the changelog for any major version bump.
2. Change the exact version (`package==x.y.z`) in the `.in` file.
3. Regenerate the lockfile:

        uv pip compile requirements.in --universal --python-version 3.14 --generate-hashes -o requirements.txt
        cd tests-playwright && uv pip compile requirements.in --universal --python-version 3.10 --generate-hashes -o requirements.txt

4. Check for known vulnerabilities: `uvx pip-audit -r requirements.txt`
5. Rebuild (`docker compose up --build`) and run the e2e tests.
6. Commit both the `.in` and the generated `.txt` files.

Notes:

- `playwright` must have the same version as the image tag in `Dockerfile.playwright` (currently 1.58.0). Playwright 1.66 was tried, but its Chromium upgrades `http://web:8081` to HTTPS and all tests fail with `ERR_SSL_PROTOCOL_ERROR`.
- `--python-version 3.14` matches the Python version in `Dockerfile` and `Dockerfile.rahti`. Keep these three in sync.

## Deploying to OpenShift Rahti 2

- Run e2e-tests
- Merge changes to main, if deploying production version
- Git push to GitHub
- Check that build is successful at https://github.com/luomus/species-challenge/actions
- Select deployment from https://console.rahti.csc.fi/k8s/ns/species-challenge/deployments
- Actions > Restart rollout
- Wait until "0 scaling to 1" disappears 
- Check that everything works

Dev is at https://100lajia-dev.luomus.fi/ and production at https://100lajia.luomus.fi/

## OpenShift setup notes

Note that in order to create MariaDB database on Rahti, PHPMyAdmin data dump does not work. You need to create the dump on the command line:

    mariadb-dump --user=USERNAME --password --lock-tables --databases DATABASENAME > ./species-challenge.sql


## Setting up new challenge

If new challenge uses taxon lists that differ from previous challenges, make new lists like this. 

* Note: if you update only the basic taxa list, you have to check that it matches the all allowed taxa list.
* Note: School contests done't have additional taxa, so basic and all taxa files are similar.

### Basic taxa list

- Add a list of basic taxa to `app/data/`, e.g. `plantae_2024.json`.

### All allowed taxa list

- Download list of all allowed taxa from Laji.fi. Use English UI to get column names in English. This link has preset filters for plant challenge:
   - https://laji.fi/en/taxon/list?target=MX.37601&onlyFinnish=true&taxonRanks=MX.species
   - Note that must contain all taxa that the basic list above contains, including non-species like 'voikukka'.
- Convert the file to json using `tools/create_name_file.py`.
- Copy this list to two places: `app/data/` (for backend) and `static/taxa/` (for frontend autocomplete), e.g. `plantae_2024_all.json`.

### Notes about handling taxon names

Taxon names are handled in local files for few reasons:

- This makes it explicit which taxa are included. Challenges might have very specific rules which taxa are included (e.g. including some genera, excluding some species), and not all these are supported by FinBIF API.
- If taxon concepts or names change, or taxa are removed during a challenge, this can create confusion with participants. Having a fixed list of taxa prevents this.
- Autocomplete works much faster with a local file than by using the FinBIF API.

## Notes

- Challenges-table has field for autocomplete-parameters, but these are not currently used. Instead autocomplete uses static file as described above.
- The UI prevents setting dates that are outside the challenge dates, and dates in the future. This relies on min & max attributes on the date field and browser validation and error messages, and has limitations based on browser.
- When challenge is in draft or closed state, editing it still needs to be possible, e.g. to anonymize or trash it. Therefore only editing species list is disabled by setting the date fields disabled, and not enabling Javascript to change them either.


#### Future: To have a new challenge type, you would need to:

- Define new types to data/challenge_vocabulary.json
- When loading participation edit form, load the challenge data to see the type
    - Router calls a helper, passes this data also to method
- On router, select template based on the type
    - Template includes additional fields (no rendering same field differently, that would create complexity)
- On method, select type-specific validator (using a function that passes the validator) to validate participation data
- This way form template and validator make sure the data is always ok.
- SQL inset & update queries need to be duplicated or automated.
- So data structure need to be defined in four places
    - Database: new fields
    - Form: new fields and UI
    - Validator: field values
    - Database query: fields and values

## Todo

### Next

* Add alternative names to autocomplete, e.g. kanttarelli
* Mobile usability
* Challenge sort order (int) for the front page - larger number shown on top
* Refactor trashing. Now issues with 
    * Should removal be completely different procedure, that only UPDATES trashed = 1, and does not UPDATE anything else?
    * field value can be "1" or true, "0" or false
    * If user removes name and then trashes the participation, saving fails, and some data disappears.
* Trim whitespace from MX codes, both on read and write
* On Safari, scroll date errors in view: https://chat.openai.com/share/cf043643-8b07-4394-b10e-30a383d54479

### Accessibility: check these

- Measure and fix remaining color contrast issues (especially error/muted states) to WCAG AA.
- Verify keyboard order and focus-visible styles on all pages at desktop + mobile widths.
- Run manual screen-reader smoke tests (VoiceOver/NVDA): landmarks, headings, form labels, status/error announcements.
- Add automated a11y checks in Playwright (axe or equivalent) for core flows (login, participation form, taxa table, admin edit).
- Test zoom/reflow at 200% and ensure no content loss or hidden controls.

### Setup

- More robust error handling and restart? Try with triggering syntax error.
- Database sorting/collation settings utf8mb4_swedish_ci?
- Backup monitoring

### Features todo

- Test:
    - Check: If some assertions fail, also trashing the participation will fail, which can leave undeleted participations behind.
    - Login fails intermittently with "TypeError: can only concatenate str (not "NoneType") to str"
- For 2025:
    - Handling higher taxa (is uses adds rikkavoikukka, don't add voikukat to taxon_count)
    - Accessibility
- Later / nice:
    - Todo if simple form fullness verification field is not enough: Calculate taxon count on frontend, make backend validate this is same as taxa with dates.
    - Show challenge days also on participation form (in case challenge is open, but challenge period has not yet started)
    - If today is not within date begin and end, don't update taxon datw by clicking taxon name (now updates, but browser validation then prevents saving)
    - Move login_url, api_url, target id yms. konfiguraatiotiedostoon
    - Own data dump download
    - Admin ability to edit any participations
    - My participation species accumulation chart
    - Activity stats, e.g. users active during last 7 days, new participations
    - Maybe: Move observed species list away from challenge main page to separate page, preparing for tables that have >200 observers and species
- Bird challenges:
    - Modular authentication
    - Sorting species alphabetically
    - Language versions
    - Badges
    - Admin ability to edit any participations
- Out of scope:
    - Sorting taxa on entry form. Could cause confusion because
        - New additional taxa would not be sorted
        - Same species via basic & additional taxa would show together
        - Loses headings
        - Sorting cannot be undone, without major development, including taxon sort order to taxon lists