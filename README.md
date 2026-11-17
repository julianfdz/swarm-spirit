# NetherNet Hub

quiero crear un nuevo proyecto desde 0, se llama nethernet y es una aplicacion pensada para gestionar una red de agntes ia de empelados digitales para una empresa u organizicon tengo el prompt que me ha sacado chatpgt pero solo tienes que cogerlo como inspiracion : Build a very simple, clean web admin panel for a product called “NetherNet”.

Concept:

NetherNet is “A network of digital workers” (daemons). Each daemon is a background process/agent that stays alive, waits for triggers, runs tasks, and reports status/logs. This first version is only a watcher/monitor dashboard (no complex setup, no heavy configuration).

Slogan (show it under the title):

“A network of digital workers.”

Design:

- Minimal, cyberpunk-inspired but NOT dark/edgy: light background, subtle neon accents, lots of whitespace.

- Very easy UI: big headings, big buttons, clear labels.

- Responsive layout.

App structure (single page is fine):

1) Top header:

   - Left: “NetherNet”

   - Under it (small): “A network of digital workers.”

   - Right: a simple status pill: “System: Online” (green) or “Degraded” (yellow)

2) Main content:

   - Section title: “Daemon Watcher”

   - A simple search bar: “Search daemons…”

   - Three filter chips: All / Running / Sleeping / Error

3) Daemon list (table or cards, keep it simple):

   For each daemon show:

   - Name (e.g., “news-scraper”, “formatter”, “publisher”, “n8n-trigger”)

   - Status badge: Running / Sleeping / Error

   - Last run time (mock data)

   - Next trigger (mock data)

   - Small actions: “View logs” button

4) Right side (or modal) when clicking “View logs”:

   - A very simple log viewer with last 20 lines (mock data)

   - Buttons: “Restart daemon”, “Stop”, “Start” (only UI, no real backend needed)

Data:

- Use mock data (8–12 daemons).

- Include a small “Last updated: just now” text.

Tech:

- Use a modern stack (React + simple components). No authentication. No backend.

- Keep code clean and minimal.

Goal:

Generate the UI only: a simple first panel that visually communicates “watching a network of daemons” without complexity.

;; basciamente ahora mismo de momento quiero una vista / que sea una pequeña landing que decriba el concepto y tal pero muiy muy simple y un boton de login que te lleve de momento sin nada de bbdd ni nada simplemente te lleve ya a la app donde tenemos una vista solo de momento en la que salen los swam, que son enjambres, pinchas en u swarm y te salen los daemons de ese swarm que basicamente quiero que sean como celdas tipo cards pero sin margin que representen con pixelart a  ese empelado daemon y entras en cada uno y ves su prompt, unicamente haz eso y nada mas . crea estos swarm de ejemplo con mock data y 3 o 4 daemons por swarm de ejemplo para que se entienda el mpv, para eso me tienes que poner un swam concreto de caso de ejemplo que es el diario de ia de alcatnarilla que un peridodico digital que basciament es full ia, tiene un agente que screpea noticas relaciones con alcntarilla otro que coge eso y crea un articulo y otro que procesa ese articulo y lo sube all bbdd y otro que es el programador, pero todo datos mock y estetica cyberpunk

This project was built with [Lovable](https://lovable.dev).

## Build with Lovable

Continue developing this project in the [Lovable editor](https://lovable.dev/projects/a71c8f1b-2802-4b86-ae85-6737406e8d0e).

- **Ship faster**: describe what you want to build and Lovable handles the code.
- **Stay in sync**: every change made in Lovable is committed straight to this repository.
- **Full ownership**: this code is yours. Push to `main` on GitHub and your changes sync back into Lovable, ready for your next prompt.

## Development

Prefer working locally? You need Node.js and npm — [install with nvm](https://github.com/nvm-sh/nvm#installing-and-updating).

```sh
git clone <this-repository-url>
cd <repository-name>
npm i
npm run dev
```
