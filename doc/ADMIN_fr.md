L'app ne fonctionne qu'à la racine de son domaine : son interface et son API utilisent des URL absolues, elle ne peut donc pas être hébergée sous un sous-chemin (`/hastebin`). Un déplacement vers un sous-chemin via `yunohost app change-url` casserait l'interface web.

Les options sont gérées dans `__INSTALL_DIR__/config.yaml`, que le paquet réécrit à chaque installation/mise à jour — éditez-le avec précaution.

Les pastes sont de simples fichiers sous `__DATA_DIR__/documents`.

Le service journalise dans le journal systemd : `journalctl -u __ID__`.
