# Spotify Wrapped Dashboard — Power BI

Power BI dashboard built on a personal Spotify streaming export, visualising listening
behaviour: top artists and tracks, listening time by month, genre mix, and artist
segmentation.

Companion to the SQL analysis in
[Spotify-Wrapped-2025-for-Sanket](https://github.com/snktwghde/Spotify-Wrapped-2025-for-Sanket)
— that repo holds the queries and written insights; this one holds the visual layer built
on the same export.

## Data

Spotify personal data export: streaming history (per-play records with `endTime`,
`artistName`, `trackName`, `msPlayed`), Sound Capsule aggregates, artist-level listener
segmentation, and saved library.

## What it shows

- Listening time by month, converted from milliseconds to hours in-model
- Top artists by play time vs. top artists by unique tracks — deliberately shown side by
  side, because they are different behaviours and rank differently
- Genre distribution by stream count
- Artist segmentation (Light / Moderate / Previously Active listeners) against actual
  recorded play time

## Stack

Power BI (Power Query, DAX)

## Files

- `Sanket_Spotify_Wrapped_Analysis.pbix` — the dashboard

## How to open

Download the `.pbix` and open in Power BI Desktop (free).
