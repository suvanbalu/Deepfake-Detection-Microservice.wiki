# Hosting Backend on Google Cloud

This guide provides step-by-step instructions on how to deploy the backend of the Deepfake Detection application using Google Cloud services. The deployment process involves setting up a Docker container and using Google Cloud Run for hosting.

## Prerequisites

- Google Cloud account
- Google Cloud SDK installed on your machine
- Docker installed on your machine

## Step 1: Install Google Cloud SDK

Download and install the Google Cloud SDK from the official page to interact with Google Cloud resources directly from your local machine.

[Google Cloud SDK Installation Guide](https://cloud.google.com/sdk/docs/install)

## Step 2: Prepare Your Application

Ensure your project is ready to be containerized with Docker. Navigate to your project directory where your Dockerfile is located.

## Step 3: Build Docker Image

Create a Docker image of the Deepfake Detection application using the following command:

```bash
docker build -t deepfake-detection .
```

## Step 4: Run Docker Container Locally

To test your Docker container locally, run:

```bash
docker run -p 5000:5000 deepfake-detection
```

This command will start your application locally on port 5000.

## Step 5: Configure Google Cloud SDK

Set your Google Cloud project ID:

```bash
gcloud config set project YourGoogleProjectID
```

Replace `YourGoogleProjectID` with your actual Google Cloud project ID.

## Step 6: Enable Required Google Services

Enable the Google Container Registry service:

```bash
gcloud services enable containerregistry.googleapis.com
```

## Step 7: Tag and Push Docker Image

Tag your Docker image and push it to Google Container Registry:

```bash
docker tag deepfake-detection:latest gcr.io/YourGoogleProjectID/deepfake-detection:latest
docker push gcr.io/YourGoogleProjectID/deepfake-detection:latest
```

## Step 8: Deploy on Google Cloud Run

1. Go to the Google Cloud Console.
2. Navigate to Cloud Run under your project.
3. Click "Create Service."
4. Choose the Docker image you uploaded to Artifact Registry.
5. Customize the system requirements as per your application needs (e.g., memory, CPU).
6. Click "Deploy."

![image](https://github.com/suvanbalu/Deepfake-Detection-Microservice/assets/46626983/3806ef3b-bbee-45b6-adf3-30a72b003b03)

## Step 9: Access Your Service

After deployment, the hosted backend URL will be available in the Cloud Run service dashboard. You can use this URL to access your application hosted on Google Cloud.
![image](https://github.com/suvanbalu/Deepfake-Detection-Microservice/assets/46626983/85a9fd59-17ee-465b-a089-c56db5c4dd79)

## References

[Deploy a Flask app with Docker, Google Cloud Run, and Cloud SQL for PostgreSQL database](https://blog.devgenius.io/deploy-a-flask-app-with-docker-google-cloud-run-and-cloud-sql-for-postgresql-6dc9e7f4c434)  
[Building a Flask App using Docker and Deploy to Google Cloud Run.](https://medium.com/google-developer-experts/building-a-flask-app-using-docker-and-deploy-to-google-cloud-run-8f311ad36040)  
[Install and configure Google Cloud CLI](https://help.okta.com/oag/en-us/content/topics/access-gateway/deploy-gcp-cli.htm)  

