# Namma Arogya Davanagere

[Open the interactive portfolio](https://tarunlv-is.github.io/namma-arogya-portfolio/)

A personal, bilingual healthcare software demonstration. The Healthcare Finder includes selected facility names and addresses checked against public sources. Doctors, appointments, availability, accounts and other operational records are fictional. This website is not an official healthcare booking or emergency service.

Use the portfolio role selector to explore Citizen, Hospital Admin and Super Admin workflows. The demo includes Users, Audit Logs, simulated appointments and complaints, and sample CSV exports. Scenario changes stay in the browser. Use the single-click language control for English and Kannada.

This repository publishes the compiled React site through GitHub Pages. It uses the default HTTPS address and requires no backend. The Finder uses attributed OpenFreeMap tiles when available. Its directory list works if tiles are unavailable. Facilities with no verified coordinates remain in the list.

To publish an update, replace the previous static output with the contents of a newly verified portfolio build. Keep index.html, .nojekyll, and assets/ at the repository root. Commit only the approved public files to main. GitHub Pages publishes from main and /.
