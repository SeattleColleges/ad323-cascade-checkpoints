# AD 323 Data Engineering: checkpoints

Catch-up checkpoints for the Cascade Mobility pipeline
([starter repo](https://github.com/SeattleColleges/ad323-cascade-starter)).
Everything is in **[Releases](https://github.com/SeattleColleges/ad323-cascade-checkpoints/releases)**;
this repository holds no code of its own.

No week requires your earlier weeks to be correct. If one didn't work out,
start the next week from its checkpoint. There is no penalty; say which
checkpoint you used in that week's `WEEK_NN.md`.

| Release | Contents | Use it for | Published |
|---|---|---|---|
| checkpoint-02 | Bronze files + manifest | Week 3 | after the Week 2 due date |
| checkpoint-03 | Silver Parquet + data-quality reports | Weeks 4-9 | after the Week 3 due date |
| checkpoint-04 | Star-schema SQL + ERD | Week 5 | before Week 7 |
| checkpoint-05 | dbt project with tests and the incremental fact | Weeks 6, 8 (last step), 9 | before Week 7 |
| checkpoint-06 | Prefect flow | Weeks 8, 10 | before Week 7 |
| week07-full-year-silver | A year of silver trips for the Spark lab | Week 7 | before Week 7 |
| week10-fixture | The incident data | Week 10 | start of Week 10 |
| checkpoint-10 | Gold Parquet + passing CI setup | Week 11 | after the Week 10 due date |

Each release's notes say exactly how to drop it into your repo (usually:
unzip at the repo root and commit).

## Credits and licenses

- Trip data: Divvy / Lyft Bikes and Scooters, LLC, under the
  [Divvy Data License Agreement](https://divvybikes.com/data-license-agreement).
- Weather data by [Open-Meteo.com](https://open-meteo.com/) (CC BY 4.0).
