<div align="center">

# Simple Contacts

**A private address book for your home server. No accounts, no cloud, no dependencies.**

![Node.js 20](https://img.shields.io/badge/Node.js-20-339933?logo=nodedotjs&logoColor=white)
![Dependencies](https://img.shields.io/badge/dependencies-none-brightgreen)
![Docker Compose](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![ZimaOS / CasaOS](https://img.shields.io/badge/ZimaOS%20%2F%20CasaOS-ready-4c8bf5)

</div>

---

## Overview

Simple Contacts keeps your contacts on your own server instead of a phone vendor's cloud. It has a fast list on the left, a detail view on the right, and everything is stored in one JSON file that you can read, copy and back up.

The server uses only the built-in modules of Node.js, so there is nothing to install and nothing to update.

## Screenshots

| Light theme | Dark theme |
| :---: | :---: |
| ![Light theme](docs/screenshots/list-light.png) | ![Dark theme](docs/screenshots/list-dark.png) |

> The screenshots show invented sample contacts created for this documentation.

## Features

- Contact list grouped alphabetically, with a detail panel for the selected contact.
- Fields for first name, last name, company, relationship, birthday, address and notes.
- Several phone numbers, email addresses and social profiles per contact, each with its own label.
- Contact photos, resized in the browser before upload, with coloured initials as the default.
- Favourites.
- Instant search across names, company, relationship, phone numbers, email addresses and social profiles.
- Light and dark themes, remembered by the browser.
- Export all contacts as a backup file, and import a backup to add missing contacts.
- No dependencies and no database.

## How it works

```mermaid
flowchart LR
    Browser["Browser<br/>list, search and detail view"] -->|"REST API (JSON)"| Server["Node.js server<br/>built-in modules only, port 8080"]
    Server --> File[("data/contacts.json")]
    Browser -->|"loads"| Static["public/<br/>HTML, CSS and JavaScript"]
    Server --> Static
```

## Project structure

```text
simple-contacts/
├── app/
│   ├── server.js              HTTP server and REST API
│   └── public/                Web interface
│       ├── index.html
│       ├── app.js             Interface logic
│       └── styles.css         Styles
├── data/
│   └── .gitkeep               Placeholder so the folder exists in the repository
├── docker-compose.yml         Docker Compose file for ZimaOS / CasaOS
└── docs/
    └── screenshots/           Images used in this README
```

## Installation on ZimaOS or CasaOS

### 1. Copy the files to your server

Create the folder `/DATA/AppData/simple-contacts/app` on your server and copy the **contents** of the repository's `app` folder into it, so that `server.js` sits directly inside `/DATA/AppData/simple-contacts/app`. The `data` folder is created for you, and the `docs` folder and the compose file do not need to be copied.

```text
/DATA/AppData/simple-contacts/
├── app/
│   ├── server.js        <- copy
│   └── public/          <- copy the whole folder
└── data/                <- created automatically
    └── contacts.json        all of your contacts
```

### 2. Add the app

1. Open the **Custom Install** option in your ZimaOS or CasaOS dashboard.
2. Choose **Import** and paste the contents of `docker-compose.yml`.
3. Click **Install**.

There is no dependency download, so the app starts straight away. Open `http://<server-ip>:8088`.

## Configuration

| Variable | Default in compose | Description |
| --- | --- | --- |
| `PORT` | `8080` | Port inside the container. The compose file publishes it on host port `8088`. |
| `DATA_DIR` | `/data` | Folder where `contacts.json` is stored. |

## Usage

1. Click the **+** button to add a contact. Add as many phone numbers, emails and social profiles as you need.
2. Select a contact in the list to see its details, and use **Edit** to change it.
3. Use the search box to filter the list while you type.
4. Use the favourite button on a contact to star it, and the moon or sun button at the top of the list to switch theme.
5. Open the **...** menu to **Export backup** or **Import backup**.

Importing a backup adds the contacts that are not already in your address book, identified by their ID. It never overwrites or deletes existing contacts.

## Data and backups

All contacts are stored in `/DATA/AppData/simple-contacts/data/contacts.json`, including photos. Copy that file to back it up, or use **Export backup** in the menu, which downloads `contacts-backup.json`.

## Security notes

- **Simple Contacts has no login.** Anyone who can reach the server's address can read, change and delete every contact. Run it only on a trusted home network.
- Do not expose the app to the internet. If you need remote access, use a VPN, or put it behind a reverse proxy that adds authentication and HTTPS.

## Run without Docker

You need Node.js 20 or newer. There is nothing to install.

```bash
cd app
mkdir -p ../data
PORT=8080 DATA_DIR=../data node server.js
```

Open `http://localhost:8080`.

## Troubleshooting

| Problem | What to check |
| --- | --- |
| The page does not load | Make sure `server.js` is directly inside `/DATA/AppData/simple-contacts/app`. |
| Contacts disappear after reinstalling | The `data` folder must stay mounted at `/data`. Do not delete it. |
| A photo does not upload | Choose an image file. Photos are resized in the browser and the request is limited to 15 MB. |
| The port is already in use | Another app uses `8088`. Change the first number in the `ports` entry. |
