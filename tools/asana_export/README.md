### Asana Project Export Tool

Exports an Asana project's details, sections, tasks, stories, and attachments into a local folder for offline requirement building.

#### Setup

```bash
cd fr-product/tools/asana_export
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\\Scripts\\activate
pip install -r requirements.txt
cp .env.example .env  # then edit .env to add your token
```

#### Environment

- **ASANA_ACCESS_TOKEN**: Personal Access Token from Asana

#### Usage

```bash
python export_asana_project.py <project_gid_or_url> \
  --output-dir ./asana_exports \
  --download-attachments \
  --include-subtasks
```

- **project_gid_or_url**: Either the numeric project GID or a full Asana URL
- **--output-dir**: Base output directory (default: `./asana_exports`)
- **--download-attachments**: Download attachment binaries (otherwise only metadata)
- **--include-subtasks**: Also fetch subtasks per task

#### What gets exported

- `project.json`: Project metadata
- `sections.json`: All sections in the project
- `memberships.json`: Project memberships
- `tasks/*.json`: One file per task with rich fields
- `stories/TaskGID.json`: Comments/updates per task
- `attachments/TaskGID.json`: Attachment metadata per task
- `attachments_downloads/TaskGID/*`: Downloaded attachment files (if enabled)

#### Notes
- Handles pagination and basic rate-limiting with retry and Retry-After backoff
- Avoids leaking secrets by reading token from env/.env
- Keep API usage modest to avoid 429s on very large projects
