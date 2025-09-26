# Installation Instructions (cursory - in progress)

## CLI Client Data Entry Portion

### 1. Prerequisites
- TagTracker runs in a linux environment (including Windows Subsystem for Linux).  I use Ubuntu.
- Python 3.10 or newer (`tagtracker.py` exits if an older interpreter is used).
- additional python packages:
  - for CLI client:
    - colorama (desirable but optional - supports text colouring)
    - pyfiglet (optional - shows a splash banner at startup)
  - for database and web reporting:
    - numpy
    - sklearn (part of scikit-learn - optional but required for random forest regressor estimation model to work)
- Git access to the TagTracker repository, or a copy of this source tree.
- Command-line access on the workstation that will host the data entry client.
- Optional: a command-line audio player such as `mpg321` if you intend to keep sound prompts enabled (`client_base_config.py`/`client_local_config.py`).
Tags:
- ideally, tags will be made of a one-letter colour code (eg Y=yellow) followed by a one-letter sequence (eg A-F) and a sequence number within that (eg 0-15). Example: YA14. TagTracker works best with tags of this format, and with tag numbers 0 - 15[or less].
- Each tag should have a portion that clips to the bikes, and an identically-numbered portion that is to be given to the service users.

### 2. Create directory structure and install code
Feel free to deviate from this, it's a sort of "For Dummies" simplest install
1. Create directory structure
  - mkdir TagTracker # this will be the main overall folder for the software
  - mkdir data # this will be the folder where datafiles will be saved
  - mkdir reports # 'published' report text files will go here
  - mkdir bin # this is where the code and configuration files will live
2. Install code.  Feel free to deviate especially if you're a git whiz
  - cd bin
  - git clone https://github.com/ironwoodcall/tagtracker ./
  - put TagTracker/bin onto the path.
    - edit ~/.bashrc (or equivalent)
    - export PATH="$PATH:<whatever the path is to TagTracker>/bin"

### Configure the Client
1. Create local configuration file
  - the data entry configuration file in the TagTracker/bin folder, is client_local_config.py
  - if it's missing, create by copying the CONFIG section from client_base_config.py into a new file, client_local_config.py, in the same directory.
2. Adjust site-specific values in the local configuration file:
   - `SITE_NAME`, `SITE_HANDLE`, and optional `DATA_OWNER` notice text.
   - Tag lists (`REGULAR_TAGS`, `OVERSIZE_TAGS`, `RETIRED_TAGS`) and colour name mappings.
   - Operating hours (`SEASON_HOURS`, `SPECIAL_HOURS`) and behaviour flags such as `INTERNET_MONITORING_FREQUENCY` or `PUBLISH_FREQUENCY`.
   - Sound settings, including the player executable path, if audio prompts are desired.
3. Confirm that paths such as `DATA_FOLDER`, `REPORTS_FOLDER`, and `ECHO_FOLDER` point to writable locations on this workstation. Adjust them if the default relative paths do not suit your deployment.

### 4. Prepare Runtime Directories
1. Create any folders referenced in the local config (`../data`, `../reports`, `../support`, etc.).
  If you followed the cookbook above, these should exist and be pointed to by the config variables.
2. Ensure the TagTracker operator has write permission to those folders; the CLI performs a writability check on startup.

### 5. Verify the Installation
1. Run `tagtracker` (or from the bin directory, `python3 tagtracker.py`)
2. Confirm that the splash screen renders correctly, the configured data owner notice appears, and no configuration errors are reported.
3. Perform a quick test session (check a tag in and out) and confirm that the corresponding `.dat` file is written to the `DATA_FOLDER`.
4. If sounds are enabled, confirm they play; otherwise set `SOUND_ENABLED = False` or update the audio player path.
5. Exit TagTracker with the `exit` command and review `reports/` to ensure scheduled publishing (if enabled) is writing output.

### 6. Operational Hand-Off
- Provide frontline staff with the TagTracker command reference (the `help` command inside the CLI) and instructions on how to launch the virtual environment and start the program at the beginning of each shift.
- Record any site-specific conventions (for example, laptop sleep policies or daily data export routines) alongside these installation notes.

## Database loading and maintenance
- With only the client, you can operate the bike parking service. Datafiles will be created, one per day, which can be later aggregated into the database. No rush.  In the meantime, you can collect statistics on each day's activity at the end of the day with the `STATISTICS` command.
- If the database is on a different server, something like an rsync daemon on that server can allow the linux data entry client to sync the datafiles every minute or so from a cron job.
- A SQLite3 database is created with create_database.sql, and loaded with db_from_datafile (or something like that). Typically in a cron job on the server.

## Web reporting
Web reporting exposes multi-day, season, and activity and inventory reporting, and daily activity estimations through HTML pages.
On my install, I use an apache web server on a separate linux server.

**TagTracker version statement at the bottom of the web pages: for this to correctly read the git version/hash and report it,
the repo (e.g. the 'bin' directory) must be marked as safe at the system level in git:**  E.g.

    `sudo git config --system --add safe.directory /home/<whatever>/TagTracker/bin`