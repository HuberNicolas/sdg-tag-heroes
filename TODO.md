# TODO

Open tasks before the repository is made public. See also [Known issues](README.md#known-issues).

## 1. Generator repository for a dummy dataset

The original data (UZH publications from ZORA, plus labels, clusters, and explanations from SDG-Scout) cannot be
published.

- [x] Back up the original data (2026-10-05): the current state of MariaDB, MongoDB and Qdrant, the folders that
  existed only inside the containers, `data/` and `env/`, on an external drive (34 GB). Made and checked with the
  private repository `sdg-tag-heroes-db-backup` (`verify --restore-test` passed); the MongoDB dump also restores into
  MongoDB 7.0
- [x] Move this machine's MongoDB to 7.0 (2026-10-05): started with an empty data folder and restored the backup
  (`sdg-backup restore … --only mongodb`); the counts match. The 8.0 data files were kept as
  `data/docker/db/mongodb/mongodb-data-8.0-before-migration/`; on 2026-12-31 they were checked against the 7.0 state
  (same `dbHash` for all databases) and deleted
- [x] Remove the old CouchDB and Redis containers and images from this machine
- [x] Create the generator repository (`sdg-tag-heroes-dataset-generator`, public on GitHub). It replaces only the
  external sources; the pipeline computes the rest:
  - [x] ZORA: fictional publications as OAI-PMH files, read with `collector.py --from-dir`
  - [x] SDG-Scout: ground-truth labels and (synthetic) explanations
  - [x] Placeholder SDG icons, SDG texts and rank tiers
  - [x] Optional abstracts written by a local model (`--mode ollama`, free) or by Claude (`--mode llm`, paid)
- [x] Load it with the regular pipeline (`utils/dummy/load_dummy_dataset.py`, one command) and test end to end in an
  isolated Docker network: collector, Dvdblk predictions, Qdrant, UMAP, BERTopic, loaders, fixtures, API, frontend
- [x] Document in the README how to load the dummy dataset
- [x] Step-by-step guide for a fresh machine (`docs/dummy-dataset.md`) and `utils/docker/create_env_files.py`
- [x] Test the dummy dataset setup on a fresh machine (Linux, kernel 7.0; see `RUN.md`)
- [x] Try `--mode ollama` (85 papers with llama3.1, about 1.5 hours on a CPU; see `RUN.md`)
- [ ] Optional: a larger dataset with model-written abstracts (`--mode ollama` with ~600 papers, or `--mode llm`) for
  more varied topics
- [ ] SDG clusters (`full_dataset_clusters.json`) are not generated; they were not used in the deployed version
- [x] UZH data in the notebooks: decided (2026-09-24) to keep the notebooks as they are. They are part of the thesis
  analysis and contain titles and abstracts (no full papers), which are also public on ZORA. The dataset itself
  (`data/`) stays unpublished.
  - `notebooks/topic_model.ipynb` and `notebooks/topic_data.json`: titles and abstracts
  - `notebooks/exploration.ipynb`: titles in Plotly outputs; `notebooks/publication_comparison.ipynb`: ZORA
    identifiers and titles; `notebooks/model_comparison.ipynb`: no publication data

## 2. Update the API collection (via openapi.json)

- [x] Regenerate the collection from `http://localhost:1002/openapi.json` with Postman's converter
  (`openapi-to-postmanv2`) and `docs/api/finalize_postman_collection.py`: all 111 requests, variables, Bearer auth,
  login test script, no passwords or tokens
- [x] Document the steps in `docs/api/README.md`
- [x] Keep the OpenAPI schema in the repository (`docs/api/openapi.json`), regenerated together with the collection

## 3. Clean up the frontend

- [x] Decide between `frontend2/` and `frontend/`: kept `frontend2/` (Nuxt UI 2, Tailwind 3, daisyUI 4). The upgrade
  to Nuxt UI 3 / Tailwind 4 / daisyUI 5 had only changed the configs; 24 components still used the old API.
- [x] Compare the files that differ: only configs, `app.vue`, and one unused import
- [x] Keep one folder named `frontend/`; the upgrade is on the branch `archive/frontend-nuxt-ui-3`
- [x] Docker `frontend` service runs the working frontend; HMR port only set in Docker (`HMR_CLIENT_PORT`)
- [x] Update the README
- [x] Log in and click through all pages (Docker, at 1280, 1920 and 3440 px)
- [x] Responsive layout for laptop to ultrawide (1280–3440 px): base layout, navigation, scenarios, exploration,
  labeling; charts follow their container (`useRedrawOnResize`)
- [x] Fix bugs found on the way: map data joined by index, quest selection looping, labeling arrows pointing at
  removed elements, `/scenarios` store imports, production build (`nuxi build`) failing
- [x] Remove broken legacy pages (`/publications`, `/publications/[id]`), replace `/about` test page
- Won't do: tablet and phone layouts (the visualisations need a large screen; decided 2026-10-05)
- [x] Install from the lockfile in `deploy/frontend.Dockerfile` (`npm ci`); newer packages (Nuxt 3.21, Nuxt UI 2.22)
  broke the layout. Do not upgrade the frontend packages without checking the layout.
- [x] Fix `deploy/frontend.prod.Dockerfile`: npm lockfile, Node 20, larger build heap, API address at runtime
  (`NUXT_PUBLIC_API_URL`); tested with the running API. A `.dockerignore` keeps `data/` out of the build context
- [x] Start page and `/login`: use the existing `none` layout (was `empty`, which does not exist)
- [x] Clean up build warnings: duplicated auto-import `createBarPlot` (unused `barPlot.ts` removed), missing
  `assets/icons/` components directory, `defineProps`/`defineEmits` imports, `size="sm"` on `UCheckbox`, chunk size
  warning for Plotly. Only the outdated Browserslist data remains (updating it changes the lockfile)
- [x] Remove `nuxt-app/` (empty starter)
- [x] Lint and format the Python code with Ruff (`ruff.toml`); fixed on the way: two `Config` classes in
  `schemas/gpt_assistant_service.py` were not indented into their schema
- [x] Remove the 113 unused local variables (Ruff F841, now enforced). 95 were `user = verify_token(...)` in the
  routes: the call stays, only the name is gone; every endpoint still answers 401 or 422 to an invalid token
- [x] Fix the ESLint findings (379 → 0): auto-fixes for template style, removed unused imports, variables and dead
  helpers, real types instead of `any`. Found on the way: the highlighted abstract was rendered with `v-html` without
  escaping its text (XSS if an abstract contained HTML); it is escaped now

## 4. Fix the dataset scripts

- [x] Fix outdated imports in `pipeline/zora/*.py` (`models.publication`, `models.author`, `models.sdg_label`, …)
- [x] Fix `models.sdg.*` imports in `utils/mariadb/load_mariadb_sdg.py` and the cluster loaders
- [x] Remove the unused `ExplainerSettings` from the scripts in `utils/dataset/`
- [x] Restore `pipeline/zora/predictor_dvdblk.py` from the first commit (it had been overwritten with `collector.py`)
- [x] Align the MongoDB collection names: the scaled explanations are written to `explanations_scaled_new`
- [x] Reducer: use `is_dim_reduced` and set `sdg`/`level` (required columns)
- Won't do: TensorFlow 2.11 for the Aurora predictors (`predictor.py`, `target_predictor.py`). The dummy dataset uses
  SciBERT, and the thesis predictions are in the backup (decided 2026-10-05)
- [x] Wrap the loader scripts in `main()` functions (19 scripts ran on import, some dropped their database);
  verified with a full dummy run and by importing the MongoDB loaders without effect
- [x] Run the whole dataset build end to end with the dummy dataset. Fixed on the way: Qdrant rejected the collector's
  placeholder prediction (silently), UMAP level numbering after skipped ranges, BERTopic `min_df` for few topics,
  required SDG columns, API crashing without CouchDB/Redis
- [x] Prediction model configurable (`PREDICTION_MODEL`, default Aurora) instead of hardcoded "Aurora"
- [x] Remove the `pipeline` and `prefect` containers: all scripts run on the host in the `pipeline/pyproject.toml`
  environment (now also with Faker, Instructor and Alembic); the dummy dataset loads with one command

## 5. Other cleanup

- [x] Stop logging the plaintext password on a failed login (`api/app/routes/authentication.py`); tokens are no longer logged either
- [x] Return 401 instead of 500 when a token is invalid (e.g. `GET /sdgs`, `/banks/latest`, `/wallets/latest` wrap the
  `HTTPException` in a 500)
- [x] Remove the `backend` service from `docker-compose.yml` (the `backend/` folder no longer exists)
- [x] Update the port table in `docs/docker.md`
- [x] Remove CouchDB and Redis (containers, connectors, dependencies, docs); no feature used them
- [x] Remove Prefect: the flow was never updated after the first commit and no longer matched the scripts
  (`utils/dummy/load_dummy_dataset.py` runs the pipeline instead)
- [x] Remove unused code and packages (checked 2026-09-26): 11 frontend components, 2 composables, 1 store, a
  middleware that was never registered, an unlinked page (`/publications/labels/[id]`), unused images and CSS;
  npm packages `@nuxt/content`, `@nuxt/image`, `@vueuse/nuxt`, `@formkit/auto-animate`, `d3fc`, `interactjs`,
  `lodash-es`, `tsparticles-engine`; Python packages `peft`, `h5py`, `keybert`, `python-multipart`; `zen.py`,
  `enums/messages.py`, `utils/randomizer.py`, the metrics request/response schemas, `deploy/entrypoint.frontend.sh`,
  `alembic.ini.example`, `alembic/env.py.example`
- [x] Add an example env file for `portainer.env`

## 6. Before publishing

- [x] Add a license: MIT for the code (`LICENSE`); third-party data and assets are excluded in the README
- [ ] Add the thesis title, link, and supervisors to the README
- [ ] Credit SDG-Scout and the research group
- [x] Check for secrets (2026-09-24): tracked files and the whole git history contain no API keys, JWTs, real
  passwords or env files, only the placeholder values of the `*.env.example` files. The commits carry the UZH
  e-mail addresses `nicolas.huber2@uzh.ch` and `nhuber@ifi.uzh.ch` as author
- [ ] Repeat the secrets check now and then (the repository is public since September 2026); the notebooks stay as
  they are (decision of 2026-09-24)

## 7. Frontend redesign: mechanics to look at later

The visual redesign (2026-10, design tokens in `frontend/assets/css/tailwind.css`, light and dark theme) changed no
game logic. These points came up on the way and are left for later:

- [ ] `NavigationBar.vue` polls `checkUpdates()` every 10 s (the comment says every minute) and never clears its two
  `setInterval`s, so they pile up when the component is mounted again
- [ ] The XP and coin modals are chained with fixed 3 s timeouts; a small queue would be more reliable
- [ ] `sdgIconSrc` in `NavigationBar.vue` throws when the SDG is not (yet) in the store (`sdg.icon` on `undefined`)
- [ ] `currentRank` falls back to the first rank of the user (`userSDGRank[0]`), so the navigation can show the rank
  of another SDG
- [ ] The publication map is empty until a topic is selected, and stays empty for a dataset without BERTopic topics
  (e.g. the 85-paper dummy dataset). Select all topics by default or show an empty state
- [ ] The d3 glyphs append a new `.glyph-tooltip` to `<body>` on every render and never remove it
- [ ] `scatterPlot.ts` / `scatterSDGPlot.ts` log whole data arrays with `console.log`
- [ ] The help drawer opens with an inline `onclick` and `getElementById`; a Nuxt UI `USlideover` would fit better
- [ ] The XP thresholds of the universes (0 / 6000 / 8000) are hardcoded in `WorldSelector.vue`
- [ ] The SHAP highlights stay empty until an SDG is selected (no SDG → no colour); a hint in the abstract would help
- [x] Clicking a cell on the publication map called `publicationsStore.selectedPartitionedPublications([...])` as a
  function (it is an array), which threw; fixed: a click selects that publication like a lasso around it
- [x] `handlePublicationClick` in the publication tables used `this.isOpen` inside `<script setup>` (no `this`), so
  the details modal did not open from the table; fixed, and its LLM parts (keywords, fact, summary) show one by one
- [x] Label submit: `includeAbstractSection` was not defined, so the form never reset after a submit; fixed, the
  checkbox now decides whether the marked passage is sent, and the community views reload after a submit
- [ ] An expired token does not lead back to the login; the pages stay empty with 401 errors
- [ ] `plotly.js-dist` is no longer used (the maps are drawn with d3, `composables/plots/hexMap.ts`); remove it from
  `package.json` together with a lockfile update
- [ ] Topics: the 85-paper dummy dataset has no BERTopic topics (only the outlier cluster "Miscellaneous"), so the
  topic list has a single entry. Generate a larger dataset (340–600 papers) or tune BERTopic for small datasets
- [x] Topic list: starts with all topics selected and "Reset" goes back to all (the map used to start empty)
