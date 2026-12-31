# Budget & Planner – Couples & Family Edition

A static browser-based planner by Her Secret Jewel.

- `index.html`: public fictional sample demo; changes live in memory and reset when the page reloads. It never reads or writes browser storage.
- `buyer/index.html`: separate personal edition; blank first setup and a dedicated localStorage key. Personal entries stay in that browser; export/import JSON backups when switching devices.
- Both pages are deliberately marked noindex. This is not authentication or access control; GitHub Pages URLs can be opened by anyone who has the link.
- There is no account creation, bank connection, cross-device synchronization or backend storage. Hosting the static HTML does not upload any budget records. Do not put personal budget backups in this repository.
- Deploy the repository root through GitHub Pages. No build step is required; `.nojekyll` serves the files directly.
