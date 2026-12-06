---
layout: post
title: "How to create MCP server for faceware pyportal"
permalink: /_posts/PyportalMCP
---

- If uv not installed 

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```
- Create a project

```bash
uv init mcp_faceware_portal
```

- install venv

```bash
uv venv --python 3.11
source .venv/bin/activate
```

- install libs

```bash
uv add "mcp[cli]"  faceware-pyportal==1.1.0 setuptools

# install
uv pip sync pyproject.toml
# or
uv pip install -e .
```

The `main.py` is

```python
from dotenv import load_dotenv
load_dotenv()

from mcp.server.fastmcp import FastMCP
from faceware.pyportal import PortalClient
from faceware.pyportal.job import TrackingModel
from faceware.pyportal.job_result import JobStatus
import logging
import asyncio
import os
import typer


mcp = FastMCP("faceware-portal",     
              description="Annotate a video with Faceware Portal")


@mcp.tool()
async def annotate_video(file_path: str):
    """
    Annotate a video with Faceware Portal.

    Args:
        file_path: The path to the video file to annotate.

    Returns:
      The path to the annotated video file.
    """
    logging.basicConfig(level=logging.INFO)

    API_KEY = os.getenv("FACEWARE_API_KEY")
    TENANT_ID = os.getenv("FACEWARE_TENANT_ID")
    PROJECT_ID = os.getenv("FACEWARE_PROJECT_ID")
    PORTAL_API_BASE = os.getenv("FACEWARE_PORTAL_API_BASE")
    if not all([API_KEY, TENANT_ID, PROJECT_ID, PORTAL_API_BASE]):
        typer.secho("FATAL: Missing environment variables in .env file.", fg=typer.colors.RED)
        raise typer.Exit(1)
    
    client = PortalClient(
        access_token=API_KEY,
        organization_id=TENANT_ID
    )

    project = await client.get_project(PROJECT_ID)

    job = await project.submit_job(
        actor_name="Sample",
        tracking_model=TrackingModel.HEAD_CAM,
        video_file_path=file_path
    )

    while await job.get_status() not in [JobStatus.COMPLETED, JobStatus.FAILED]:
        print("waiting for job status to change")

    if job.status is JobStatus.COMPLETED:
        file_folder = os.path.dirname(file_path)
        file_name = os.path.basename(file_path).split('.')[0]
        controls_download_file_path = os.path.join(file_folder,
                                                f'{file_name}_controls.json')
      
        await job.download_control_data(controls_download_file_path)
        print(f"Downloaded controls to {controls_download_file_path}")
        return controls_download_file_path
    print(f"Job failed with status {job.status}")
    return None


if __name__ == "__main__":
    mcp.run(transport="stdio")
```

We can setup the mcp like this, e.g. cursor editor
```json
{
	"mcpServers": {
		"faceware-portal": {
			"command": "uv",
			"args": [
				"--directory",
				"/YOUR_PATH/mcp_faceware_portal",
				"run",
				"main.py"
			]
		}
	}
}
```

In cursor editor chat, type

```
please annotate this video using "faceware-portal" tool @/MY_SAMPLE_FOLDER/Hungry_Purple_Dinosaur.mov
```