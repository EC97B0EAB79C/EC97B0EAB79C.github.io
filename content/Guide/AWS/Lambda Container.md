---
title: Lambda with a Container Image
---
AWS Lambda can run a function from a container image in Amazon ECR. These steps build a Python function, test it on your computer, and deploy it.

## Install

1. Install Docker, Buildx, and the AWS CLI:
   ```bash
   sudo pacman -S docker docker-buildx aws-cli-v2
   sudo systemctl enable --now docker.service
   ```
2. Let your user run Docker. This group gives root rights.
   ```bash
   sudo usermod -aG docker $USER
   ```
3. Log out and log in again.
4. Give the AWS CLI your credentials:
   ```bash
   aws configure
   ```

## Files

Make a folder with these three files.

**`lambda_function.py`**
```python
def handler(event, context):
    name = event.get("name", "World")
    return {
        "statusCode": 200,
        "body": f"Hello {name}",
    }
```

**`requirements.txt`**: the packages that your function needs. For this example, the file is empty.

**`Dockerfile`**
```dockerfile
FROM public.ecr.aws/lambda/python:3.15

COPY requirements.txt ${LAMBDA_TASK_ROOT}
RUN pip install -r requirements.txt

COPY lambda_function.py ${LAMBDA_TASK_ROOT}
CMD ["lambda_function.handler"]
```

## Build

```bash
docker buildx build --platform linux/amd64 --provenance=false -t my-function .
```

- `--platform`: the image must have the architecture of the function. For an `arm64` function, use `linux/arm64`.
- `--provenance=false`: without it, Buildx can add provenance data to the image, and Lambda does not accept such an image.

## Test on Your Computer

The AWS base image has an emulator of the Lambda runtime.

1. Start the container:
   ```bash
   docker run --rm --platform linux/amd64 -p 127.0.0.1:9000:8080 my-function
   ```
2. In a second terminal, send an event:
   ```bash
   curl "http://localhost:9000/2015-03-31/functions/function/invocations" -d '{"name": "Lambda"}'
   ```
   The answer is `{"statusCode": 200, "body": "Hello Lambda"}`.
3. Press `Ctrl+C` in the first terminal to stop the container.

## Push to ECR

In these commands, replace `123456789012` with your account ID and `us-east-1` with your region.

1. Create the repository (one time only):
   ```bash
   aws ecr create-repository --repository-name my-function --region us-east-1
   ```
2. Log Docker in to ECR:
   ```bash
   aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin 123456789012.dkr.ecr.us-east-1.amazonaws.com
   ```
3. Tag the image:
   ```bash
   docker tag my-function:latest 123456789012.dkr.ecr.us-east-1.amazonaws.com/my-function:latest
   ```
4. Push the image:
   ```bash
   docker push 123456789012.dkr.ecr.us-east-1.amazonaws.com/my-function:latest
   ```

## Create the Function

1. In the Lambda console, select **Create function**, and then **Container image**.
2. Enter a function name.
3. Enter the image URI, or browse to the image in ECR.
4. Select the architecture of your image (`x86_64` for `linux/amd64`).
5. Create the function. The console can make the execution role for you.

## Update the Function

A new push does not change the function. It continues to use the image that it had.

1. Build, tag, and push the image again.
2. Tell Lambda to use the new image:
   ```bash
   aws lambda update-function-code --function-name my-function --image-uri 123456789012.dkr.ecr.us-east-1.amazonaws.com/my-function:latest --region us-east-1
   ```
