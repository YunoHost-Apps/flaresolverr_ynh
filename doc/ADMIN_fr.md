## Utilisation avec la suite arr

FlareSolverr écoute uniquement sur `127.0.0.1:__PORT__` — il est joignable par
les apps du même serveur, pas de l'extérieur.

Puis dans Lidarr/Prowlarr/Radarr/Sonarr, champ Proxy (Indexers) :
`http://127.0.0.1:__PORT__`

Test : `curl http://127.0.0.1:__PORT__/health`
