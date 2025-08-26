

# MLflow Tracking Server with PostgreSQL Backend

This project deploys an MLflow tracking server with:
- PostgreSQL backend store
- Local filesystem artifact storage
- Multi-user support with proper permissions

## Prerequisites

- Docker and Docker Compose installed
- Unix-like system (Linux/macOS) for permission management
- Admin privileges for initial setup

## Quick Start

1. Clone this repository:
   ```bash
   git clone https://ArcheiothikiSA@dev.azure.com/ArcheiothikiSA/ACAI%20Research/_git/Arch-MLFlow-container
   cd Arch-MLFlow-container
   ```

2. Initialize the project structure:
   ```bash
   mkdir -p mlflow_data/{postgres,artifacts}
   chmod -R 777 mlflow_data  # Temporary loose permissions
   ```

3. Start the services:
   ```bash
   docker-compose up -d
   ```

4. Set proper permissions (run after initial startup):
   ```bash
   docker-compose exec postgres-db chown -R postgres:postgres /var/lib/postgresql/data
   sudo groupadd mlflow_users
   sudo chgrp -R mlflow_users ./mlflow_data
   sudo chmod -R 775 ./mlflow_data/artifacts
   sudo chmod -R 770 ./mlflow_data/postgres
   ```

5. Add users to the `mlflow_users` group:
   ```bash
   sudo usermod -aG mlflow_users username1
   sudo usermod -aG mlflow_users username2
   ```
   Users must logout and login after being added.

## Configuration (optional)

Edit the `.env` file for these settings:
- `POSTGRES_USER`: Database username
- `POSTGRES_PASSWORD`: Database password
- `POSTGRES_DB`: Database name
- `MLFLOW_DEFAULT_ARTIFACT_ROOT`: Artifact storage path

## Using MLflow

```python
def setup_experiment(experiment_name, description=None, tags=None, tracking_uri="http://192.168.60.6:6969"):
    """
    Sets up an MLflow experiment. Creates it if it doesn't exist, and sets or updates
    the description and tags if provided. Also sets the experiment as active.

    Parameters:
    - experiment_name (str): The name of the experiment.
    - description (str, optional): The description for the experiment.
    - tags (dict, optional): A dictionary of tags to set for the experiment.
    - tracking_uri (str): The URI of the MLflow tracking server.
    """
    # Set the tracking URI globally
    mlflow.set_tracking_uri(tracking_uri)
    client = MlflowClient()
    experiment = client.get_experiment_by_name(experiment_name)

    # Prepare tags dictionary
    tags_dict = tags.copy() if tags else {}
    if description:
        tags_dict["mlflow.note.content"] = description

    if experiment is None:
        try:
            # Experiment does not exist; create it with tags
            experiment_id = client.create_experiment(name=experiment_name, tags=tags_dict)
            print(f"Created new experiment: '{experiment_name}' (ID: {experiment_id})")
        except MlflowException as e:
            if e.error_code == "RESOURCE_ALREADY_EXISTS":
                # Experiment exists in a deleted state; restore it
                experiment = client.get_experiment_by_name(experiment_name)
                client.restore_experiment(experiment.experiment_id)
                print(f"Restored deleted experiment: '{experiment_name}' (ID: {experiment.experiment_id})")
                experiment_id = experiment.experiment_id
            else:
                raise
    else:
        experiment_id = experiment.experiment_id
        # Update description and tags if provided
        for key, value in tags_dict.items():
            client.set_experiment_tag(experiment_id, key, value)
        print(f"Using existing experiment: '{experiment_name}' (ID: {experiment_id})")

    # Set the experiment as active
    return mlflow.set_experiment(experiment_name)


    

experiment = setup_experiment(
                        experiment_name=experiment,
                        tags=experiment_tags,
                        description=experiment_description
                    )
```

View artifacts directly:
```bash
ls ./mlflow_data/artifacts
```

## Maintenance

- **Restart services**:
  ```bash
  docker-compose down
  docker-compose up -d
  ```

- **Add new users**:
  ```bash
  sudo usermod -aG mlflow_users newuser
  ```

- **Backup data**:
  ```bash
  cp -r ./mlflow_data /backup_location
  ```

- **Reset permissions** (if needed):
  ```bash
  sudo chgrp -R mlflow_users ./mlflow_data
  find ./mlflow_data -type d -exec chmod 775 {} \;
  find ./mlflow_data -type f -exec chmod 664 {} \;
  ```

## Troubleshooting

1. **Permission denied errors**:
   - Verify users are in the `mlflow_users` group
   - Run permission reset commands above
   - Check `ls -l ./mlflow_data` output

2. **Database connection issues**:
   - Verify PostgreSQL is running: `docker-compose logs postgres-db`
   - Check connection string matches `.env` file

3. **Artifact storage problems**:
   - Verify volume mounts in `docker-compose.yml`
   - Check artifact directory permissions

## Security Notes

- Change default credentials in `.env` before production use
- Consider adding TLS/SSL for production deployments
- Regularly backup the `mlflow_data` directory

## Architecture

```
Client → MLflow Server (port 6969)
              │
              ├── PostgreSQL (port 5432)
              └── Local Artifact Storage
```

