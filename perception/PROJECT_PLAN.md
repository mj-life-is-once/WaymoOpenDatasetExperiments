# Mini AV Data Lakehouse & Curation Pipeline

## Project idea

Build a small local data lakehouse that turns Waymo Open Dataset shards into queryable, versioned tables. The goal is not to train a vision model. The goal is to practice the pipeline work that AV and Physical AI teams actually do: ingest heterogeneous driving data, normalize schemas, index metadata, mine rare scenarios, and keep a record of why each frame was kept or dropped.

The working subset is capped so the project stays finishable on a Mac. Motion scenes are small. Perception segments are not: one Perception TFRecord is about 1 GB, so 50–100 Perception scenes would be tens of gigabytes. Start with **about 50–100 Motion scenes**, then add **a few Perception segments** and **a few End-to-End scenes**, and grow only if disk and runtime stay comfortable.

## Why this project

The Motion analysis already extracts trajectories, builds interaction graphs, and compares `validation` with `validation_interactive`. This project turns that one-off notebook workflow into a reusable curation pipeline, then uses Perception as the first new modality.

The useful skills here are:

- schema design across Motion, Perception, and End-to-End data
- metadata indexing separate from raw sensor blobs
- scenario tagging and hard-case mining
- data provenance and reproducibility

If a task turns into CUDA debugging or training a deep vision model, stop and pull back.

## Scope

| Item | Choice |
| --- | --- |
| Working subset | ~50–100 Motion scenes; a few Perception and E2E scenes first |
| Local stack | DuckDB or Polars first; PySpark only if the tables outgrow a laptop |
| Storage | Apache Parquet, with a simple bronze / silver / gold layout |
| Optional table format | Lance or a Delta-like layout, only after Parquet queries work |
| Orchestration | A few Python jobs or a lightweight runner, not a full cluster |
| Cloud stretch | One weekend maximum: upload ~1–2 GB of curated Parquet and run one query |

## Data sources

| Dataset | What to extract first | What to defer |
| --- | --- | --- |
| [Motion](https://waymo.com/open/data/motion/) | Agent trajectories, map polylines, interaction pairs | Full re-download of every shard |
| [Perception](https://waymo.com/open/data/perception/) | Frame timestamps, ego pose, calibration, 3D box labels, class counts, box density | Heavy raw point-cloud processing |
| [End-to-End](https://waymo.com/open/data/e2e/) | Camera frame references, ego-motion, waypoints, scenario tags | Training an end-to-end driving model |

Perception `Frame` records already contain the fields needed for metadata indexing: `timestamp_micros`, vehicle `pose`, camera and LiDAR calibration in `context`, `laser_labels`, and `camera_labels`. Raw JPEG bytes and LiDAR range images can stay as blob references until a later phase.

## Target schema

Use one query key across modalities: `(scene_id, timestamp)` or `(scene_id, frame_id, object_id)`.

A first silver / gold layout:

| Table | Grain | Example columns |
| --- | --- | --- |
| `scenes` | one row per scene | `dataset`, `scene_id`, `split`, `source_shard`, `n_frames` |
| `frames` | one row per frame | `scene_id`, `frame_id`, `timestamp`, `ego_x`, `ego_y`, `ego_heading` |
| `objects` | one row per object per frame | `scene_id`, `frame_id`, `object_id`, `class`, `x`, `y`, `length`, `width` |
| `sensors` | one row per sensor per frame | `scene_id`, `frame_id`, `sensor_name`, `blob_uri`, `calibration` |
| `scenario_tags` | one row per scene or frame | `scene_id`, `tag`, `score`, `kept`, `drop_reason` |
| `lineage` | one row per curation run | `run_id`, `source_shard`, `output_table`, `rule_version` |

The gold layer should support a query such as: find scenes where a pedestrian is within 10 m while the ego vehicle is turning.

## Phase 1: Unify ingestion and schema normalization (Week 1–2)

1. Keep the existing Motion extraction, and write trajectories, map features, and interaction pairs to Parquet keyed by `(scene_id, frame_id, object_id)`.
2. Download a small Perception subset. Parse `Frame` protos into metadata tables: timestamp, ego pose, calibration matrices, object class counts, and bounding-box density.
3. Store camera JPEGs and LiDAR payloads as files or blob references. Do not decode every point cloud yet.
4. If time remains, extract End-to-End camera references, ego waypoints, and scenario tags into the same scene / frame keys.
5. Deliver a silver / gold Parquet schema that can be queried by `scene_id` and `timestamp`.

**Done when:** one DuckDB or Polars query can join Motion objects and Perception boxes for the downloaded subset.

## Phase 2: Curation and hard-case mining (Week 3–4)

ML researchers usually want rare, high-value scenes, not every frame.

1. Write a curation job that tags scenes with features such as sudden deceleration, high agent density, near-miss proximity, sharp turns, and simple occlusion flags.
2. Record lineage: which raw shard produced which curated subset, and why a frame was kept or dropped.
3. Save the curated subset as a versioned Parquet snapshot.
4. Optional cloud stretch, one weekend maximum: upload the curated Parquet (~1–2 GB) to a GCP bucket and run one BigQuery or script query.

**Done when:** a tagged subset can be rebuilt from the raw shards plus the lineage table.

## Phase 3: Downstream consumer and write-up (Week 5)

1. Reuse the Motion graph analysis as a consumer of the curated tables. Show that the pipeline can feed graph features or structured batches into a PyTorch `DataLoader` or a small benchmark.
2. Write a one-page `README.md` with an architecture diagram and explicit trade-offs:
   - why Parquet rather than TFRecord for the curated layer
   - why metadata indexing is separate from raw sensor blobs
   - how partitioning and sharding would scale the same design 100×

**Done when:** the README explains the pipeline without requiring the reader to open every notebook.

## Suggested folder layout

```text
perception/
  PROJECT_PLAN.md
  README.md
  raw/                  # downloaded Perception shards; keep out of git
  bronze/               # parsed metadata, close to the source schema
  silver/               # normalized scene / frame / object tables
  gold/                 # curated scenario subsets
  jobs/                 # ingest, tag, and lineage scripts
```

## Out of scope

- Training a detector, tracker, or end-to-end driving model
- Full Perception download
- Heavy LiDAR decoding before the metadata tables work
- A production Spark or Kubernetes deployment

## First concrete steps

1. Confirm local disk budget and download 2–3 Perception validation segments.
2. Parse one `Frame` and print timestamp, pose, class counts, and calibration keys.
3. Write those fields to a Parquet `frames` / `objects` table.
4. Join that table to one Motion scene on a shared time or scene key only after both sides have a stable schema.
