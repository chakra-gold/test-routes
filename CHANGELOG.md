# Changelog

All notable changes to this project are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/). There are no tags or releases, so entries are grouped by date.

## [Unreleased]

## [2018-01-17]

### Added
- Repository with MIT license and a Node `.gitignore`.
- "test fillet" server (`fillet-rest`): Koa 2 on port 1337, `GET /` hello route and `POST /route`, which validates
  `origin`, `destination` and `waypoints` and returns Google Maps directions through `google-maps-direction`.
- `npm start` script (`nodemon index.js`) and a README with the run commands.
