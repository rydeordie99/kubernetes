# Kuberetes YML config files for single node

Ensure the following environment variables are set (directory paths without trailing slash):

K3S_DATA_DIR  
K3S_MEDIA_DIR  
K3S_DOMAIN_NAME  
K3S_TZ    
K3S_PUID  
K3S_PGID  
K3S_SMTP_USERNAME  
K3S_SMTP_PASSWORD

K3S_TRAEFIK_EMAIL  
K3S_DOCUSEAL_PASSWORD  
K3S_VAULTWARDEN_PASSWORD  
K3S_GUACAMOLE_PASSWORD


Allow github action to deploy automatically to server

OR

apply manually with env substituted yml with the following command:

`for f in bentopdf/*.yml; do envsubst < $f | kubectl apply -f -; done`
