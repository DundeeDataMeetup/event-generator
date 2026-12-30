# event-generator

## Overview

`event-generator` is a Python toolset for managing events, tickets, and attendee questions for Dundee Data Meetup using the Tito API. It provides scripts to automate the creation of events, bulk ticket releases, and attendee question management.

## Features

- **Automated Event Creation:** Generate recurring events (e.g. last Tuesday of each month) with templated descriptions, banner and social sharing images, and venue details.
- **Bulk Ticket & Question Management:** Interactively create ticket releases and attendee questions for multiple events.

## Limitations

The banner image, social sharing image and venue are set using parts of the Tito API that are not officially documented, so they could stop working without notice. If `generate-events.py` prints a `WARNING` for any of them, set it manually in the Tito dashboard.

## Prerequisites

- Python 3.14 or higher
- [uv](https://github.com/astral-sh/uv) for package management

## Setup

### 1. Install Dependencies

Install the required dependencies using uv:

```bash
uv sync
```

### 2. Set Up Environment Variables

Create a `.env` file in the root of the project and add the following environment variables:

```
API_TOKEN=your_tito_api_token
```

- `API_TOKEN`: Your Tito API token for authentication. This can be generated from <https://id.tito.io/api-access-tokens>

### 3. Usage

#### Generate Events

To generate events for a given year using a Markdown template:

```bash
uv run generate-events.py 2027
```

- This will read `event_description_template.md` and create events for each month's last Tuesday in the given year.
- The year is required and must not be in the past.
- Add `--dry-run` to print the requests without sending anything to Tito. No API token is needed.
- Tito fetches [`banner.png`](assets/banner.png) and [`social.png`](assets/social.png) from the `main` branch on GitHub, so push any image changes before running the script.
- The venue details are set in `VENUE` at the top of `generate-events.py`.

#### Bulk Update Tickets & Questions

To interactively create ticket releases and attendee questions for upcoming events:

```bash
uv run bulk-update.py
```

- You will be prompted to select actions and events via the command line.

## Files

- [`generate-events.py`](generate-events.py): Script for automated event creation.
- [`bulk-update.py`](bulk-update.py): Script for bulk ticket and question management.
- [`event_description_template.md`](event_description_template.md): Markdown template for event descriptions.
- [`additional_info_template.md`](additional_info_template.md): Markdown template for additional event information.
- [`assets/`](assets/): Banner and social sharing images.
- [`pyproject.toml`](pyproject.toml): Project configuration and dependencies.
