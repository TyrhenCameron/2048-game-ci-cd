  ## 2048 Game - AWS CI/CD Pipeline

  Containerized 2048 game deployed to AWS with a full CI/CD pipeline.

  ## Architecture

  GitHub → CodePipeline → CodeBuild → ECR → ECS Fargate

  ## Tech Stack

  - **Container:** Docker, Nginx
  - **Registry:** Amazon ECR
  - **Compute:** Amazon ECS Fargate
  - **CI/CD:** AWS CodeBuild, CodePipeline
  - **Source:** GitHub

  ## How It Works

  1. Push code to `main` branch
  2. CodePipeline triggers automatically
  3. CodeBuild builds Docker image (linux/amd64)
  4. Image pushed to ECR
  5. ECS Fargate deploys new container

  ## Local Development

  ```bash
  docker build -t 2048-game .
  docker run -p 80:80 2048-game

  Then open http://localhost

  Credits

  Game source cloned from https://github.com/techwithlucy/ztc-projects

  Tutorial: Tech With Lucy - Advanced AWS Projects
