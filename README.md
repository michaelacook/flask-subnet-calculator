# Subnet Calculator

This is a simple subnet calculator app that runs on Python and Flask. The goal of this project was to begin understanding containerization and simple container orchestration as well as learning to implement a basic CI/CD pipeline. The repo and commit history for this project is a little messy as I have tinkered with the setup in order to solidify my understanding of the various moving parts.

The application runs on a lightweight Python container and sits behind an Nginx reverse proxy. GitHub Actions is used with a self-hosted runner to build and push the application to the Docker registry before pulling and starting it on an Ubuntu server instance in my home lab. A service account with non-root privileges runs the GitHub Actions runner and runs the application.

GitHub recommends making repos with self-hosted runners private due to the risk of a malicious pull request compromising the self-hosted runner. I am not following this best practice because my self-hosted runner is powered off when not in use and I do not plan to merge any pull requests. 

At last commit, the CI/CD pipeline was working and deploying successfully to production.

## Running the application:

Clone the repository and move into project directory:

`git clone https://github.com/michaelacook/flask-subnet-calculator.git && cd flask-subnet-calculator`

Run the application:

`docker compose up -d`
