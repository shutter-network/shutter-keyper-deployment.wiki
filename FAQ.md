## Table of Contents
[Deployment](#deployment)
- [How to apply changes from a docker-compose override](#how-to-apply-changes-from-a-docker-compose-override)

## Deployment

### How to apply changes from a docker-compose override

In our deployment, we use additional Compose file, such as:

```
-f docker-compose.loki.yml
```

so any override will not be included, unless by using the below command:

```
docker compose -f docker-compose.yml
-f docker-compose.loki.yml
-f docker-compose.override.yml
up -d
```
