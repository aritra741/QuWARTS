# QuWARTS

<p align="center">
  <img src="docs/vldb-best-demo-trophy.png" alt="Trophy" width="140">
</p>

<p align="center">
  <strong>Best Demo Award (Honorable Mention)</strong><br>
  VLDB 2026
</p>

<p align="center">
  <strong>Live website:</strong> <a href="https://quwarts-papers.vercel.app/">https://quwarts-papers.vercel.app/</a>
</p>

**Query Workload Aware Relational Table Synthesis from Unstructured Text**

Part of my work on [unstructured text analysis](https://www.aritramazumder.com/unstructured-text-analysis/).

QuWARTS answers analytical SQL queries—filters, aggregations, and joins—over a corpus of unstructured documents. A *reference workload* guides an offline synthesis pass that discovers a schema, extracts tables, and normalizes entities. Online queries then run over the materialized tables, with incremental extraction only when a query mentions an attribute that was not in the reference workload.

The system targets high answer quality without paying per-query extraction cost at runtime.

## Demo

<p align="center">
  <video src="https://users.cs.utah.edu/~afariha/quwarts.mp4" controls width="720" playsinline>
    <a href="https://users.cs.utah.edu/~afariha/quwarts.mp4">Watch the VLDB 2026 demo</a>
  </video>
</p>

<p align="center">
  <a href="https://users.cs.utah.edu/~afariha/quwarts.mp4">Watch the VLDB 2026 demo video</a>
  ·
  <a href="https://quwarts-papers.vercel.app/">Try the live website</a>
</p>

## How it works

```
Documents + reference SQL workload
        │
        ▼
  Offline synthesis
    schema discovery → table population → entity normalization → attribute index
        │
        ▼
  Materialized SQLite tables
        │
        ▼
  Online query
    cache hit → execute SQL
    unseen attribute → index lookup → extract → augment → execute SQL
```

| Stage | Role | Module |
|---|---|---|
| Schema discovery | Infer tables, attributes, and keys from the workload | `quwarts.lattice_planner` |
| Table population | Extract values from relevant document chunks | `quwarts.extractor`, `quwarts.sieve_synthesizer` |
| Entity normalization | Map synonymous mentions to a canonical form | `quwarts.entity_resolver` |
| Attribute index | Locate chunks that mention attributes outside the workload | `quwarts.attribute_index` |
| Online execution | Run SQL, or extract a column/row delta when needed | `quwarts.delta_engine`, `quwarts.runner` |

## Dataset

This repository includes the **NBA Players** corpus from UDA-Bench:

| Path | Contents |
|---|---|
| `source_data/Player/` | 216 documents (141 players, 30 teams, 16 owners, 29 cities) |
| `Query/Player/` | Reference and held-out SQL workloads |
| `Data/Player/` | Ground-truth tables (`player.db` and CSVs) |

## Requirements

- Python 3.9+
- [Ollama](https://ollama.ai/) with `qwen2.5:7b-instruct`

Storage is local **SQLite**. No database server is required.

## Installation

```bash
git clone https://github.com/aritra741/QuWARTS.git
cd QuWARTS

python3 -m venv venv
source venv/bin/activate
pip install -e .
python -m spacy download en_core_web_sm

# Terminal 1
ollama serve

# Terminal 2
ollama pull qwen2.5:7b-instruct
```

`./setup.sh` performs the same steps interactively.

## Usage

### Command line

```bash
# Offline synthesis from a reference workload
python -m quwarts Player --preprocess --workload Query/Player/

# Online query
python -m quwarts Player --query "SELECT name, team FROM player WHERE age > 30"

# Materialized-table statistics
python -m quwarts Player --stats
```

### Python API

```python
from quwarts import QuWARTSRunner

runner = QuWARTSRunner("Player")
runner.preprocess(workload_path="Query/Player/")
result = runner.execute_query(
    "SELECT name, location, championship "
    "FROM player JOIN team ON player.team = team.name "
    "WHERE age > 30"
)
runner.close()
```

## Reproducing paper experiments

```bash
# Offline synthesis on the NBA Players workload
python experiments/preprocess_player.py

# Held-out query-awareness trend
python experiments/eval_query_awareness.py
```

Outputs go under `results/`. Plot helper: `experiments/plot_trend.py`.

## Repository layout

```
quwarts/           # installable package
experiments/       # Player evaluation scripts
source_data/       # NBA documents
Query/             # SQL workloads
Data/              # ground-truth tables
evaluation/        # UDA-Bench metrics harness
tests/             # unit tests
```

```bash
pytest tests/
```

## Citation

If you use QuWARTS, please cite:

Aritra Mazumder, Whanhee Cho, and Anna Fariha. [QuWARTS: Query Workload Aware Relational Table Synthesis from Unstructured Text](https://www.vldb.org/pvldb/vol19/p4530-mazumder.pdf). PVLDB, 19(12): 4530–4533, 2026.

```bibtex
@article{mazumder2026quwarts,
  author  = {Mazumder, Aritra and Cho, Whanhee and Fariha, Anna},
  title   = {{QuWARTS}: Query Workload Aware Relational Table Synthesis from Unstructured Text},
  journal = {Proceedings of the VLDB Endowment},
  volume  = {19},
  number  = {12},
  pages   = {4530--4533},
  year    = {2026},
  url     = {https://www.vldb.org/pvldb/vol19/p4530-mazumder.pdf}
}
```

## License

MIT. See [LICENSE](LICENSE).
