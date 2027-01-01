# Minimal Open-Source AV Ingestion Pipeline (Perception-Only)

## The Lean Stack (All Local, Zero Servers)

| Role | Tool | Why it fits a small scope |
| :--- | :--- | :--- |
| **Parsing raw shards** | `tensorflow` (CPU-only, just for `TFRecordDataset`) or pure `protobuf` | Reads `.tfrecord` files in a streaming loop with low memory. |
| **Metadata transforms** | **Polars** (or **DuckDB**) | Fast, Apache Arrow-based, runs in-process on Parquet with no cluster. |
| **Storage format** | **Apache Parquet** + local folders (`blobs/`) | Separates heavy JPEG/LiDAR payloads from queryable metadata. |
| **Curation & querying** | **DuckDB** (SQL) | Lets you query Parquet directly on disk with zero import step (e.g., `SELECT * FROM 'data/silver/objects_3d/*.parquet'`). |
| **Config & validation** | **PyYAML** + **Pydantic** (or simple `assert` checks) | Versioned curation rules (`rules_v1.yaml`) and lightweight data-quality checks. |
| **Runner** | Plain Python CLI / `Makefile` | Three runnable scripts (`make ingest`, `make silver`, `make gold`). |

---

## Right-Sized Scope
* **Data size:** Start with **2 Perception validation segments** (~2 GB total). That gives you ~400 frames—plenty to test joins, edge cases, kinematics, and curation rules without filling your SSD.
* **No raw point-cloud decoding:** Extract camera JPEGs to `data/blobs/` so you can visually inspect them, and record LiDAR metadata/byte sizes only.
* **No orchestrator daemon:** A simple `Makefile` or CLI flag (`--overwrite`) is enough to demonstrate idempotency and reproducibility.

---

## Folder Layout

```text
av-perception-mini/
  Makefile                      # make ingest | make silver | make gold
  pyproject.toml                # polars, duckdb, pyyaml, pydantic, waymo proto
  configs/
    rules_v1.yaml               # curation thresholds
  data/                         # gitignored
    raw/                        # 2x *.tfrecord segments
    blobs/                      # extracted camera JPEGs (<segment>/<frame>/<cam>.jpg)
    bronze/                     # raw parsed Parquet per segment
    silver/                     # cleaned frames, sensors, objects_3d, objects_2d
    gold/                       # versioned frame_tags + lineage_runs
  src/
    01_ingest.py                # TFRecord -> blobs/ + bronze/
    02_build_silver.py          # bronze/ -> silver/ (Polars)
    03_curate_gold.py           # silver/ -> gold/ (DuckDB SQL + lineage)
    04_dataset_preview.py       # tiny lazy loader reading gold/ + blobs/
```

---

## The 4 Small Steps (About 1–2 Weeks Total)

### Step 1: Ingest 1–2 Segments to Bronze + Blobs (`01_ingest.py`)
* Compute a SHA-256 hash of the `.tfrecord` file. Check `data/gold/lineage_runs.parquet`—if that hash is already marked `success`, skip it (unless `--overwrite` is passed).
* Stream through each `Frame` proto one at a time:
  * Write each camera JPEG to `data/blobs/<segment_id>/<frame_id>/<camera_name>.jpg` and record `blob_uri` and `byte_size`.
  * Keep LiDAR as metadata only (sensor name, calibration matrix, byte length).
  * Dump frame metadata, ego pose (`4x4` matrix), and raw 3D/2D box labels to `data/bronze/<segment_id>/`.
* **Done when:** Running `make ingest` twice skips the already-ingested segment with zero duplicate rows.

### Step 2: Normalize to Silver with Polars (`02_build_silver.py`)
Build four clean, typed Parquet tables partitioned by `segment_id`:
* `frames`: `segment_id`, `frame_id`, `timestamp_micros`, `ego_x`, `ego_y`, `ego_z`, `ego_yaw`, `ego_speed_mps`, `ego_accel_mps2` (computed with window lag over `timestamp_micros`).
* `sensors`: `segment_id`, `frame_id`, `sensor_type`, `sensor_name`, `blob_uri`, `byte_size`, `extrinsic`, `intrinsic`.
* `objects_3d`: `segment_id`, `frame_id`, `object_id`, `type`, `center_x`, `center_y`, `center_z`, `length`, `width`, `height`, `heading`, `num_top_lidar_points`.
* `objects_2d`: `segment_id`, `frame_id`, `camera_name`, `object_id`, `type`, `center_x`, `center_y`, `length`, `width`.
* **Done when:** A quick DuckDB query returns frame counts, ego speed range, and object class distribution across your segments.

### Step 3: Curate Gold & Track Lineage with DuckDB (`03_curate_gold.py`)
* Read thresholds from `configs/rules_v1.yaml`:
  * `close_pedestrian_m: 10.0`
  * `high_density_boxes: 20`
  * `hard_braking_mps2: -2.5`
  * `min_lidar_points: 1` (flag/drop occluded boxes)
* Run one DuckDB SQL query over `data/silver/*.parquet` to tag each frame (`is_kept`, `tags`, `drop_reason`).
* Save the snapshot to `data/gold/rule_v1/frame_tags.parquet` and append a row to `data/gold/lineage_runs.parquet` (`run_id`, `rule_version`, `input_rows`, `kept_rows`, `duration_sec`).
* **Done when:** You can change a threshold in `rules_v2.yaml`, re-run `make gold` in under a second, and compare `v1` vs `v2` kept-frame counts without touching raw `.tfrecord` files.

### Step 4: Tiny Lazy Loader + 1-Page README (`04_dataset_preview.py`)
* Write a ~30-line Python script (or PyTorch `Dataset`) that queries `gold/rule_v1/` with DuckDB for `close_pedestrian` frames and lazily opens only those matching JPEGs from `blob_uri`.
* Document the numbers you actually measured in `README.md`:
  * Raw `.tfrecord` size vs. `blobs/` size vs. `silver/` Parquet size
  * Frames/sec ingestion speed on your laptop
  * **Why this scales conceptually** (what you would swap at 100× scale—e.g., local disk → S3/GCS, single-process Python → Ray/Spark, Parquet → Iceberg/Lance).

---

If you want to start right away, I can give you the starter code for `01_ingest.py` or a sample `rules_v1.yaml` + DuckDB curation query.