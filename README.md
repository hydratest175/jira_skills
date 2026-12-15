echo "=== CONFIGURATION DU DEV CONTAINER ACTUEL ==="
docker inspect "$(hostname)" --format '{{index .Config.Labels "devcontainer.config_file"}}'

echo "=== DOSSIER D ORIGINE ==="
docker inspect "$(hostname)" --format '{{index .Config.Labels "devcontainer.local_folder"}}'

echo "=== VOLUMES DU CONTENEUR ACTUEL ==="
docker inspect "$(hostname)" --format '{{range .Mounts}}{{println .Name .Source "->" .Destination}}{{end}}'

echo "=== ANCIEN CONTENEUR ==="
docker inspect 59cb921820b6 --format '{{json .Mounts}}'

echo "=== CONTENEURS EXISTANTS ==="
docker ps -a --format '{{.ID}} | {{.Names}} | {{.Status}}'

echo "=== VOLUMES SOFTWARE COMPANION ==="
docker volume ls --format '{{.Name}}' | grep -Ei 'opencode|sc-backup'

echo "=== VERSION OPENCODE ==="
opencode --version

echo "=== MODELES DISPONIBLES ==="
opencode models thales-azure-sso