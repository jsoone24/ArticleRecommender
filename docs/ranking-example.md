# Rank three fictional articles

Start in `server/` with the Python 3.12 environment from the
[Django setup](../README.md#check-the-django-project) activated. The example
calls both ranking modules directly. You can skip the Django commands,
broker and Android build.

The reader opens article 1. It shares two keywords with article 2 and none
with article 3. The numbers are sample weights, not scores from a live crawl.
The `본문` column stores a URL, as in the original crawler.

Run this in a POSIX shell. All input and output files stay in a temporary
directory, which Python removes when the example finishes.

```sh
python - <<'PY'
import csv
from contextlib import chdir
import sqlite3
from pathlib import Path
from tempfile import TemporaryDirectory
from recommender.py import User_update, DB_similarity

with TemporaryDirectory() as tmp, chdir(tmp):
    profile = Path("recommender/userprofile/demo")
    profile.mkdir(parents=True)
    rows = [
        ["aid", "oid", "sid1", "sid2", "본문", "robot", "camera", "music"],
        [1, 1, 1, 1, "https://example.org/?aid=0000000001", 0.8, 0.2, 0.0],
        [2, 1, 1, 1, "https://example.org/?aid=0000000002", 0.7, 0.3, 0.0],
        [3, 1, 1, 1, "https://example.org/?aid=0000000003", 0.0, 0.0, 1.0],
    ]
    for folder in ("articleDB", "recommender/py/articleDB"):
        Path(folder).mkdir(parents=True)
        with open(f"{folder}/2020-09-05_DB.csv", "w", encoding="utf-8") as f:
            csv.writer(f).writerows(rows)

    db = sqlite3.connect(profile / "recorddb")
    db.execute("CREATE TABLE tb_record (link TEXT, articledate TEXT)")
    db.execute("INSERT INTO tb_record VALUES (?, ?)", (rows[1][4], "2020-09-05"))
    db.commit()
    db.close()

    User_update.main("demo")
    DB_similarity.main("demo")
    db = sqlite3.connect(profile / "recommenddb")
    for link, score in db.execute("SELECT link, similarity FROM tblink ORDER BY similarity DESC"):
        print(link, round(score, 3))
    db.close()
PY
```

Look for the link ending in `0000000002` above the one ending in `0000000003`.
The article the reader opened can also appear in the list. The ranker does
not filter out previously read articles. With pandas 2, the ranker may
print `SettingWithCopyWarning` and `FutureWarning` messages.

This checks the profile update, ranking and SQLite output for a single read.
It does not test the crawler, multiple updates, network requests or the Android UI.
