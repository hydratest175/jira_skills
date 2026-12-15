echo "=== CONFIGURATION ACTUELLE ==="; docker inspect "$(hostname)" --format '{{index .Config.Labels "devcontainer.config_file"}}';

echo "=== DOSSIER D ORIGINE ==="; docker inspect "$(hostname)" --format '{{index .Config.Labels "devcontainer.local_folder"}}';

echo "=== VOLUMES ACTUELS ==="; docker inspect "$(hostname)" --format '{{range .Mounts}}{{println .Name "->" .Destination}}{{end}}';

echo "=== ANCIEN CONTENEUR ==="; docker inspect 59cb921820b6 --format '{{json .Mounts}}';

echo "=== CONTENEURS EXISTANTS ==="; docker ps -a --format '{{.ID}} | {{.Names}} | {{.Status}}';

echo "=== VERSION OPENCODE ==="; opencode --version;

echo "=== MODELES DISPONIBLES ==="; opencode models thales-azure-sso;