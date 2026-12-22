# Article Recommender

We built the first Android prototype in 2020 to recommend Naver News articles
based on each reader's history. It received an Encouragement Prize at
Soongsil University's Smart System Competition.

The original crawler used TextRank to extract keywords. The Django backend
updates each reader's keyword profile and ranks articles by cosine similarity.

In 2026, I used AI coding tools to help update the Android build and improve
how the server handles file uploads and request signing.

[Try the ranking example](docs/ranking-example.md) with three fictional articles.
It runs locally without Android, a web server or a connection to Naver.
The original article collection is not included. The crawler and the ranking
scripts also expect different dates and directories, as described below.

## How the recommender works

1. On startup, the [Android client](androidApp/app/src/main/java/com/example/project/StartScreen.java)
   downloads a SQLite database of ranked links and fetches the article metadata.
2. The client records opened articles in `recorddb`. [MainActivity](androidApp/app/src/main/java/com/example/project/MainActivity.java)
   attempts to upload the file when Android destroys the activity. An abrupt
   shutdown can interrupt this step.
3. [Django](server/recommender/views.py) saves the upload and queues a
   [Celery task](server/recommender/tasks.py). It updates the reader's profile,
   then scores articles against that profile.
4. The worker writes up to 100 ranked links to `recommenddb`. The app reads
   the new list on its next launch.

[User_update.py](server/recommender/py/User_update.py) multiplies each existing
keyword weight by `1 + 100 × article_weight`, normalizes the weights and
drops entries tied for the minimum. [DB_similarity.py](server/recommender/py/DB_similarity.py)
uses scikit-learn to compare the profile with the article vectors. The scores
reflect keyword overlap. The ranking uses no data from other readers.

## Check the Django project

Use Python 3.12 and a POSIX shell. Start in the repository root.

```sh
cd server
python3.12 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements.txt
test -f .env || cp .env.example .env
```

Review the local settings in `.env`. Load them **before** running Django
commands. The project reads environment variables directly.

```sh
set -a
. ./.env
set +a
python manage.py check
python manage.py migrate
python manage.py runserver 127.0.0.1:8080
```

For background processing, start a Celery broker and run the worker from
`server/` in a second terminal with the same settings.

```sh
. .venv/bin/activate
set -a
. ./.env
set +a
celery -A django_project worker -l info
```

These steps start the services. The app also needs the article data and
a default recommendation database. A new user receives an error if
`recommender/userprofile/default/recommenddb` is missing.

## Data and compatibility

Paths below are relative to `server/` when starting the scripts there.

| Stage | Input or output expected by the current code |
|---|---|
| [Crawler](server/crawler/crawlling/crolling.py) | Writes category files under `articleInfo/2020-09-05/`. |
| [Matrix builder](server/crawler/crawlling/Make_DB.py) | Reads September 6 and 7, 2020 and writes daily CSVs to `articleDB/`. |
| Profile update | Reads `recommender/py/articleDB/2020-09-05_DB.csv` and processes records for September 5. |
| Ranking | Reads `articleDB/2020-09-05_DB.csv`. |

Running these scripts in sequence with their defaults will not produce
the files the worker expects. The [offline example](docs/ranking-example.md)
supplies the same test matrix at both paths.

The crawler also imports `requests`, `newspaper` and `konlpy`, which
[requirements.txt](server/requirements.txt) does not list. Its
`gensim.summarization` imports and `DataFrame.append` call are incompatible
with the declared Gensim and pandas versions. Treat the crawler as historical
code until those dependencies and the data paths are updated.

Keep reading histories, generated databases and scraped content out of Git.
They may contain reading preferences, copyrighted material or contact information.

## Android client

The [app build](androidApp/app/build.gradle) targets Android API 36 with a
minimum of API 23. Use JDK 17 or later and the Gradle wrapper. Set
`SERVER_BASE_URL` and `REQUEST_SIGNING_SECRET` in your local Gradle user
properties. The app needs an HTTPS endpoint and the same signing secret
as the server. The local Django HTTP server alone cannot serve the app.

```sh
cd androidApp
./gradlew assembleDebug
```

## Data exchange and privacy

| Request | SQLite file | Contents |
|---|---|---|
| `GET /recommender/SendUserFile/<id>` | `recommenddb` | `tblink` holds article links and similarity scores. |
| `POST /recommender/GetUserFile/<id>` | `recorddb` | `tb_record` holds links, publication dates and reading times. |

The client uses a per-install ID. The [request check](server/recommender/auth.py)
covers the method, path and timestamp. The shared key is embedded in the APK,
so it cannot establish who owns a reading history. With debug mode on and
no signing key configured, the server accepts unsigned requests.
Keep that configuration local and use fictional data.
