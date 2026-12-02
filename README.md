# Complexe Pilote Dashboard

A single-page web dashboard interface for a project/community platform. The repository contains the front-end implementation in `index.html`.

## Overview

The interface is built with HTML, CSS, and JavaScript. The page includes dashboard-style sections and interactive forms for managing platform content such as rooms, activities, announcements, and Kanban tasks. It uses the Supabase JavaScript client for backend data operations.

## Technologies

- HTML5
- CSS3
- Vanilla JavaScript
- Supabase JavaScript client
- Google Fonts: Space Grotesk, Inter, and JetBrains Mono

## Run locally

1. Clone the repository.
2. Open `index.html` in a browser for a static front-end inspection.
3. To use the data-backed features, configure a Supabase project and the appropriate client-side project URL and publishable/anonymous key in the application.

**Security:** Never put a Supabase service-role key, database password, or other privileged secret in browser code or commit it to this repository. Use Supabase Row Level Security and least-privilege policies for data access.

## Configuration and deployment

This repository currently contains a single HTML file. A separate backend deployment guide, database schema/migrations, and public demo URL have not been added, so those details should be documented once the project’s actual Supabase setup and deployment are confirmed.

## Project status

Front-end dashboard implementation. Backend-dependent interactions require valid Supabase configuration and database tables/policies matching the operations in the source.

## Author

**Mohamed Chandoul** · [GitHub](https://github.com/mohamedchandoul71-blip) · [LinkedIn](https://www.linkedin.com/in/mohamed-chandoul-1a3a5832a/)
