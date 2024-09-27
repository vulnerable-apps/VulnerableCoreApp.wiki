Building:

```bash
docker compose build
docker tag vulnerablecoreapp-core-app insecureapps/vulnerable-core-app:latest
docker push insecureapps/vulnerable-core-app:latest
```

Docker compose:

```yaml
services:
  vulnerable-core-app:
    image_name: insecureapps/vulnerable-core-app:latest
    container_name: vulnerable-core-app
    ports:
    - 5000:80
```