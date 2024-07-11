## Get certs in current setup
```bash
docker compose --file app/docker-compose.prod.yaml run --rm certbot certonly --webroot --webroot-path /var/www/certbot/ -d www.can-i-cai.de -d can-i-cai.de -d backend.can-i-cai.de
```

