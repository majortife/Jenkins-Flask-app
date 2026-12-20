# Flask Portfolio — Jenkins CI/CD Project

A simple, responsive personal portfolio built with Python, Flask, HTML, and CSS.

This project serves as a hands-on DevOps project implementing an end-to-end CI/CD pipeline using Jenkins, Docker, and AWS EC2 to automate testing, containerization, image publishing, and deployment of a Flask application.

## Features
- Single-page personal portfolio with a responsive dark-themed interface
- About Me, Technical Skills, and Contact sections
- Flask-powered backend with automated `pytest` and syntax checks
- Docker containerization and image tagging by Jenkins `${BUILD_NUMBER}`
- Automated CI/CD pipeline with Jenkins running on AWS EC2
- Docker image publishing to Docker Hub using Jenkins credentials

## Tech Stack
- **Python & Flask** — Web application
- **HTML & CSS** — Frontend interface
- **pytest** — Automated testing
- **Git & GitHub** — Source code management
- **Docker & Docker Hub** — Containerization and image registry
- **Jenkins** — CI/CD automation
- **AWS EC2** — Hosting environment

## Project Structure
```text
Jenkins-Flask-app/
├── .dockerignore
├── .gitignore
├── Dockerfile
├── Jenkinsfile
├── README.md
├── app.py
├── requirements-dev.txt
├── requirements.txt
├── static/
│   └── style.css
├── templates/
│   └── index.html
└── tests/
    └── test_app.py
```

## Running the Application Locally
Install the Python dependencies:
```bash
pip install -r requirements.txt
```

Start the Flask application:
```bash
python3 app.py
```

Access the application at `http://localhost:5000`.

## Running with Docker
Build the Docker image:
```bash
docker build -t flask-app .
```

Run the container:
```bash
docker run -d --name flask-app -p 5000:5000 flask-app
```

Access the application at `http://localhost:5000`. To stop the container:
```bash
docker stop flask-app
```

## Jenkins CI/CD Pipeline
The pipeline is defined in `Jenkinsfile` and runs on Jenkins hosted on an AWS EC2 instance.

**Prerequisite:** Configure a Jenkins Username with Password credential using the ID `docker_access` for Docker Hub authentication.

**Pipeline Stages:**
1. **Checkout SCM** — Pulls the latest code from the `main` branch on GitHub.
2. **Code Quality & Testing** — Creates a Python virtual environment, installs dependencies from `requirements-dev.txt`, checks syntax with `python -m compileall`, and runs `pytest`.
3. **Build Image** — Builds the Docker image and tags it with the Jenkins `${BUILD_NUMBER}`.
4. **Docker Login and Image Push** — Authenticates to Docker Hub via `withCredentials` (`--password-stdin`) and pushes the tagged image.
5. **Deploy to EC2** — Pulls the tagged image, removes the previous `flask-app` container if present, and starts the updated container on port `5000` with `--restart unless-stopped`.
6. **Verify Deployment** — Waits briefly, checks container status with `docker ps`, and runs a `curl` health check against `http://127.0.0.1:5000/`.

## Author
**Adeyeye Boluwatife**  
DevOps & Backend Engineering Enthusiast  
- GitHub: [majortife](https://github.com/majortife)
- LinkedIn: Adeyeye Boluwatife

## Acknowledgements
This project was adapted from the Flask Portfolio repository by Shubham Gour Tech. The original application was simplified and personalized for hands-on Jenkins, Docker, and CI/CD practice.

## License
Refer to the original repository's license and attribution requirements.