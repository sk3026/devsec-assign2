# Assignment 2: Dockerize a Flask App with CI Check

## How to Build and Run
```bash
docker build -t myapp .
docker run -d -p 5000:5000 myapp
```

## Health Check Output
```bash
curl localhost:5000/health
```
**Output:**
```json
{"status":"ok"}
```

## Task 4: Bugs & Fixes
1. **`FORM python:3.12-slim`** -> Typo in Dockerfile instruction (`FORM` instead of `FROM`). **Fix:** Change to `FROM python:3.12-slim`.
2. **`COPY`** -> Missing source and destination paths, causing a build syntax error. **Fix:** Change to `COPY . .`.
3. **`RUN pip install -r requirement.txt`** -> Typo in filename (missing `s`). **Fix:** Change to `RUN pip install -r requirements.txt`.
4. **`docker run -p 5000:8080 myapp`** -> Port mismatch: Flask listens on container port `5000`, not `8080`, making the app unreachable. **Fix:** Change to `docker run -p 5000:5000 myapp`.
# devsec-assign2
"# devsec-assign2" 
