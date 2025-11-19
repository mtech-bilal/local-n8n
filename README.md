# n8n Setup

## Quick Start

Start n8n:
```bash
docker-compose up -d
```

Stop n8n:
```bash
docker-compose down
```

View logs:
```bash
docker-compose logs -f
```

## Access Credentials

- **URL**: http://localhost:5678
- **Username**: admin
- **Password**: admin123

## Notes

- Data is persisted in a Docker volume named `n8n_data`
- n8n will automatically restart unless manually stopped
- To change credentials, edit the `docker-compose.yml` file and restart the container
