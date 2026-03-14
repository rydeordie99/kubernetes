ensure the following environment variables are set (example in bracket):

K3S_DATA_DIR (/home/k3s/data)
K3S_MEDIA_DIR (/media)
K3S_DOMAIN_NAME (example.com)
K3S_TZ (America/Edmonton)
K3S_PUID (1000)
K3S_PGID (1000)
K3S_SMTP_USERNAME
K3S_SMTP_PASSWORD

K3S_TRAEFIK_EMAIL
K3S_DOCUSEAL_PASSWORD
K3S_VAULTWARDEN_PASSWORD
K3S_GUACAMOLE_PASSWORD

Allow github action to deploy automatically to server

OR

apply manually with env substituted yml with the following command:
for f in bentopdf/*.yml; do envsubst < $f | kubectl apply -f -; done
