# Bahnmonitor

Private web app for live tracking of the commuter routes Friedrichsdorf ⇄ Eschborn Süd and Friedrichsdorf ⇄ Frankfurt Hbf.

- Data: Transitous (MOTIS 2 API, https://api.transitous.org), called directly from the browser (CORS allowed)
- Map: Leaflet + OpenStreetMap tiles
- No backend, no build step: three static files

## Endpoints used

| Endpoint | Purpose | Interval |
|---|---|---|
| `/api/v1/plan` | next connections incl. realtime | every 2 min, only while the tab is visible |
| `/api/v1/map/trips` | segments of trains on the relevant lines, positions interpolated client-side | every 30 s |
| `/api/v1/trip` | stop list of the followed train | every 30 s |

Transitous asks for coordination above ~720 `/plan` requests per day. One user at about 30 per hour is well below that.

## Deployment (IONOS, nginx)

The nginx site serves `/var/www/bahnmonitor` as a static root (see below). The directory is a clone of this repo.

First install on the server:

```bash
sudo rm -rf /var/www/bahnmonitor
sudo git clone https://github.com/dirkp136/bahnmonitor.git /var/www/bahnmonitor
```

Update:

```bash
ssh dirk@tagwerk.dirkpenne.de 'cd /var/www/bahnmonitor && sudo git pull'
```

nginx site:

```nginx
server {
    server_name bahn.dirkpenne.de;
    root /var/www/bahnmonitor;
    index index.html;
    add_header Cache-Control "no-cache";
    location ~ /\.git { deny all; }
    # listen 443 ssl managed by certbot
}
```

On the phone: open the page in Chrome → "Zum Startbildschirm hinzufügen".

## Configuration

Home stations, shortcuts, map lines and contact are at the top of the script in `index.html` (`STOPS`, `QUICK`, `MAP_LINES`, `CONTACT`).

## Transitous usage policy

Attribution in the footer is required. Before regular use, publish the code under an open-source licence. No commercial use.
