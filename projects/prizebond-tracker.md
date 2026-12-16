# Prizebond-Tracker Pakistan
**Live on Google Play:** https://play.google.com/store/apps/details?id=com.anchorsofts.prizebondtracker
**Role:** Solo developer: design, build, data pipeline, Play Store release (AnchorSofts)

A mobile app that replaces an old Windows XP desktop tool for checking Pakistani National Savings prize bonds.

**Features**
- Check bond numbers against every official draw; save "My Bonds" and get matched automatically
- Scan bonds with the phone camera (on-device text recognition)
- Draw results and schedule, prize tax calculator (filer / non-filer), step-by-step claim guide
- English and Urdu, light and dark themes, works offline
- New draws reach users without an app update (JSON feed on GitHub Pages)

**Engineering**
- React Native + Expo Router, TypeScript, expo-sqlite local database
- Python pipeline that converts and merges the legacy MS Access (.mdb) exports into SQLite, deduplicating overlapping draw windows
- EAS builds, Play closed testing (12+ testers, 14 days) → production release

**Demo video:** media/prizebond-tracker.mp4
