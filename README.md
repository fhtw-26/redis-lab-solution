# Redis lab — solution

Solution files for [exercise 10 of the Redis notebook](https://github.com/fhtw-26/sdc-4-docker-compose/blob/8f662dbc92939973801e4abc9f8f5186e0d1c933/optional-lab-redis/redis-introduction.ipynb): a Compose stack with **frontend, backend, Redis and worker**. The application code stays in the course repository; this repository contains only the completed configuration and this short explanation.

## Apply and start

If you already have the course repository, keep your checkout and skip its clone command. Run the following from the directory containing both repositories:

```bash
git clone https://github.com/fhtw-26/sdc-4-docker-compose.git
git clone https://github.com/fhtw-26/redis-lab-solution.git
cp redis-lab-solution/docker-lab/docker-compose.yml sdc-4-docker-compose/docker-lab/
cp redis-lab-solution/docker-lab/backend/Dockerfile sdc-4-docker-compose/docker-lab/backend/
cp redis-lab-solution/docker-lab/frontend/Dockerfile sdc-4-docker-compose/docker-lab/frontend/
cd sdc-4-docker-compose/docker-lab
```

Create `.env` in the current `docker-lab` directory with `STABILITY_KEY=your-key` (see [the example](docker-lab/.env.example)), or export `STABILITY_KEY` in your terminal. The unchanged image generator requires a valid Stability API key, provider availability and credits. The optional GPT validation is disabled in the original code.

```bash
docker compose up --build -d --wait
docker compose logs -f worker
```

Open [Streamlit](http://localhost:8501), choose **v3**, and submit a prompt. [FastAPI docs](http://localhost:8000/docs) are also available. In Codespaces, open the corresponding forwarded port. Docker runs the worker in Linux, including on Windows hosts.

## Submit and retrieve

```bash
curl -sS http://localhost:8000/v3/images \
  -H 'Content-Type: application/json' \
  -d '{"userPrompt":"a small robot reading a book"}'
# HTTP 200: {"img_id":"..."}

curl -i http://localhost:8000/images/REPLACE_WITH_IMG_ID
# HTTP 202 while waiting; HTTP 200 with image/jpeg when ready.

curl -f http://localhost:8000/images/REPLACE_WITH_IMG_ID -o image.jpeg
```

Only save the response as a JPEG once the GET returns **200**. Keep polling the same ID; another POST creates another job. Submit several prompts to observe IDs returning while the worker is still processing earlier jobs.

## Why it works

- **Frontend:** sends requests to `http://backend:8000` through Compose's network.
- **API:** stores a function call and its arguments in RQ, then returns an image ID. It does not execute the v3 generation task.
- **Redis:** stores pending jobs and RQ metadata. Both Python services wait for its healthcheck.
- **Worker:** imports and executes `worker.gen_image_task` from the backend image. Each worker handles one job at a time.
- **Shared `images` volume:** the worker writes the JPEG to `/app/images`; the API serves the same file. The JPEG itself is not put in Redis.

Redis uses a separate volume for its append-only persistence. `docker compose down` stops the stack while keeping both volumes.

```bash
# Inspect waiting jobs and their IDs:
docker compose exec redis redis-cli LLEN rq:queue:default
docker compose exec redis redis-cli LRANGE rq:queue:default 0 -1

# Optional second worker; completion order can differ from submission order:
docker compose up -d --scale worker=2
```

## Failure discussion

The existing image endpoint checks only whether a file exists. It therefore also returns **202 forever for failed or unknown jobs**. A Compose file cannot fix that application behavior.

An improvement would enqueue with `job_id=img_id`, fetch the matching RQ job when checking the image, and distinguish pending, running, failed and unknown/expired jobs. The client should stop polling on failure or after a deadline. Retry transient errors deliberately; a queue alone does not guarantee successful generation.

The solution preserves the original endpoints and their HTTP contracts, as required by the exercise.

## Verification

Verified on 2026-12-14 against course commit `8f662db`, using Docker and the original application code:

- Both Docker images build; all four services start.
- The frontend can reach the API through `http://backend:8000`.
- With the worker stopped, three POSTs returned **200 + img_id** in 5–34 ms; each GET returned **202** and all three jobs remained queued.
- The queued jobs survived a Redis restart.
- After starting the worker, all three GETs returned **200, image/jpeg** from the shared volume.
- Two workers independently processed four further jobs.
- A deliberately failed job reproduced the existing **202 forever** behavior described above.

For this integration check only, the external Stability provider was replaced by a local generator that returned small PNGs. Redis, RQ, the original task, JPEG conversion, HTTP endpoints and volume were real. A paid Stability API generation was **not tested**.

References: [Compose healthcheck dependencies](https://docs.docker.com/compose/how-tos/startup-order/), [RQ workers](https://python-rq.org/docs/workers/).
