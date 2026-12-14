# Wildlife Sound Hub API Proxy

The [Wildlife Sound Hub API](https://api.dev.wildlifesoundhub.org/docs) is a comprehensive REST API for managing wildlife sound recordings, and the backbone of [Wildlife Sound Hub](https://dev.wildlifesoundhub.org/).

This repo extends the soundhub-api, using [api-dock](https://github.com/SchmidtDSE/api_dock) configuration, to create a versioned soundhub-api with additional models. In particular, adding new "detections" (see `/recordings/{id}/detections/` [here](https://api.dev.wildlifesoundhub.org/docs#/recordings/read_recording_detections_recordings__id__detections__get)).


## Endpoints

- **Base API**: https://eshpezgjnn.us-west-2.awsapprunner.com
- **Core SoundHub API**: https://eshpezgjnn.us-west-2.awsapprunner.com/core/latest
- **Models**: https://eshpezgjnn.us-west-2.awsapprunner.com/models/list
- **Detections**: `https://eshpezgjnn.us-west-2.awsapprunner.com/<model>/latest/recordings/{recording_id}/detections/`


## Models

Detections come from Robin runs. Robin writes one detections file for each recording of each model, and lists every current file in its index (`s3://dse-soundhub/robin/index/current_files.parquet`). The API serves every model that has detections in the index, so a model Robin adds is served after the next daily refresh (or a restart), with no config change.

**Endpoint**: `GET /models/list` lists the models. Use it instead of hard-coding model names:

```json
[
  {"name": "birdnet-native", "version": "2.4", "schema": "birdnet_native_2p4", "model_id": "birdnet-native/v2p4", "preset": "birdnet-native-detections"},
  {"name": "owl", "version": "4.0", "schema": "owl_4p0", "model_id": "owl/v4", "preset": "owl-detections"},
  {"name": "perch-native", "version": "1.8", "schema": "perch_native_1p8", "model_id": "perch-native/v1p8", "preset": "perch-native-detections"}
]
```

`name` and `version` make the model's URLs: `/<name>/<version>/...`, or `/<name>/latest/...` for the highest version. They come from Robin's `model_id` (`owl/v4` is `owl/4.0`, `birdnet-native/v2p4` is `birdnet-native/2.4`). `preset` is the Robin preset whose detections the model serves; a model with several serves the one with the most files. `schema` is api_dock's internal schema name for the model; the frontend can ignore it.

The list reads the index on each request (about 1 s), so a model Robin adds shows here at once, and its URLs work after the next daily refresh.


## Detections

Each request reads the Robin files of the recordings it names. A request for a recording with no file for the model gets 404.

**One recording**: `GET /<model>/<version>/recordings/{recording_id}/detections/`

**Several recordings**: `GET /<model>/<version>/detections/?recording=1&recording=10` (up to 50). Without `recording` the request gets 400. Add `count=true` for the number of detections of each species:

```json
[{"common_name": "Flammulated owl", "scientific_name": "Psiloscops flammeolus", "count": 2849}]
```

**Query Parameters** (both routes):
- `confidence` - Filter by minimum confidence level
- `scientific_name` - Filter by scientific name (case-insensitive)
- `common_name` - Filter by common name (case-insensitive)
- `rank` - Filter by detection rank
- `start_time` - Minimum start time, in **seconds from the start of the recording** (e.g. `start_time=30`); not a date or timestamp
- `end_time` - Maximum end time, in seconds from the start of the recording (e.g. `end_time=60`)
- `sort` - Sort field for results
- `direction` - Sort direction (ASC/DESC, default: ASC)
- `offset` - Number of results to skip
- `limit` - Maximum number of results to return

**Example**:

```bash
 curl "https://eshpezgjnn.us-west-2.awsapprunner.com/owl/latest/recordings/3/detections/?limit=5&sort=confidence&direction=desc"
 ```

**Returns**: Array of detection objects

```json
[
  {
    "id": "string - Detection identifier: <recording_id>_t<start_time>_r<rank>",
    "recording_id": "integer - ID of the source recording",
    "common_name": "string - Common name of detected species ('Unknown' if none)",
    "scientific_name": "string - Scientific name of detected species ('Unknown' if none)",
    "label": "string - The model's own label for the class",
    "confidence": "float - Detection confidence score (0-1)",
    "rank": "integer - Rank of the detection within its time window",
    "start_time": "float - Detection start time in seconds",
    "end_time": "float - Detection end time in seconds"
  }
]
```

The API renames Robin's columns to these names (`score` is `confidence`, `window_start_s` is `start_time`, ...). This keeps the existing API shape until the API follows the SoundHub standard.

---

# Development

For local development, a fastapi instance  can be launched directly using [api-dock](https://github.com/SchmidtDSE/api_dock)),

```bash
pixi run api_dock start --port 8080
```

or using docker

```bash
# Build local Docker image (requires linux/amd64 platform for pixi compatibility)
docker buildx build --platform=linux/amd64 -t soundhub-api:local .

# Run container locally (with AWS credentials for S3 access)
docker run -p 8080:8080 \
  -e AWS_ACCESS_KEY_ID="$AWS_ACCESS_KEY_ID" \
  -e AWS_SECRET_ACCESS_KEY="$AWS_SECRET_ACCESS_KEY" \
  -e AWS_SESSION_TOKEN="$AWS_SESSION_TOKEN" \
  -e AWS_DEFAULT_REGION="$AWS_DEFAULT_REGION" \
  soundhub-api:local

# Test
curl "http://localhost:8080/owl/latest/recordings/123/detections?limit=10"
```

After changes are made, the api can be (re)deployed using AWS App Runner.

---

## AWS App Runner Deployment

Deploy the API to AWS App Runner for public access. See [AWS_APPRUNNER_DEPLOYMENT.md](AWS_APPRUNNER_DEPLOYMENT.md) for the full guide. For convience the the [deploy](./deploy.sh) can be used. This script will deploy the api to apprunner, and wait for the confirmation that the deployment was successful.


```bash
./deploy.sh
```

The script is idempotent — it creates ECR, IAM roles, and the App Runner service on first run, and triggers a redeployment on subsequent runs. It builds with `--platform=linux/amd64` and binds to port 8080 (required by App Runner). 

To redeploy after changes simply run `./deploy.sh` again. It tags the image with the git commit and time (plus `-dirty` with uncommitted changes), updates the existing service to that image, waits for the deployment to finish, and prints the image that is running.

### Manage the Service

```bash
# Get the service ARN
SERVICE_ARN=$(aws apprunner list-services --region us-west-2 \
    --query "ServiceSummaryList[?ServiceName=='soundhub-api'].ServiceArn | [0]" --output text)

# Check status
aws apprunner describe-service --service-arn $SERVICE_ARN --region us-west-2

# Pause (stops instances, no compute cost)
aws apprunner pause-service --service-arn $SERVICE_ARN --region us-west-2

# Resume
aws apprunner resume-service --service-arn $SERVICE_ARN --region us-west-2

# Delete entirely
aws apprunner delete-service --service-arn $SERVICE_ARN --region us-west-2
```

### Cost
- **Active** (0.5 vCPU, 1 GB): ~$15-25/month
- **Paused**: $0 compute (ECR storage < $1/month)

--

## Testing

Endpoint smoke tests live in `api_tests/` and are driven by `api_tests/endpoints_config.yaml`. Results are written to `api_tests/results/endpoints-<target>.md`.

- for local tests you must first start the server
- when hitting the `core/latest` endpoints you must have `SOUNDHUB_SESSION_TOKEN` set as an env-var.
- the server needs AWS credentials that can read Robin's index and runs (`s3://dse-soundhub/robin/`); it reads the index at startup.
- the model suites use recordings 1 and 10, which have Robin files for every model (see `robin_recording_id` in the config).

```bash
# test local dev server
pixi run python api_tests/endpoints_tests.py

# test deployed API
pixi run python api_tests/endpoints_tests.py -n deployed

# run with a custom config or output path
pixi run python api_tests/endpoints_tests.py -c path/to/config.yaml -o path/to/results.md
```

Results are written to `api_tests/results/endpoints-local.md` (or `endpoints-deployed.md` for the deployed target).

---

## License

BSD 3-Clause
