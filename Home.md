```markdown
# Static Website for Computer Vision and ML Startup

## Overview
This project involves creating a static website for a startup specializing in Computer Vision and Machine Learning (ML) technologies. The website is built using HTML, CSS, and JavaScript, with Bootstrap for responsive design. The project is hosted on AWS EC2, deployed using Docker, and version-controlled via GitHub.

## Table of Contents

1. [Project Structure](#project-structure)
2. [Technologies Used](#technologies-used)
3. [Local Development Setup](#local-development-setup)
4. [Building and Running the Docker Image](#building-and-running-the-docker-image)
5. [Deploying on AWS EC2](#deploying-on-aws-ec2)
6. [Handling Persistence and IP Issues on EC2](#handling-persistence-and-ip-issues-on-ec2)
7. [GitHub Repo Structure](#github-repo-structure)
8. [Contributing](#contributing)
9. [License](#license)

## Project Structure

```
├── index.html                # Home page
├── about.html                # About page
├── contact.html              # Contact page
├── assets/
│   ├── css/
│   │   └── style.css         # Custom styles
│   └── images/
│       └── logo.png          # Company logo
└── Dockerfile                # Docker configuration file
```

## Technologies Used

- **HTML5**: For structuring the content of the pages.
- **CSS3 & Bootstrap**: For styling and ensuring responsive design.
- **JavaScript**: For page interactions and realigning the menu for different screen sizes.
- **Docker**: To containerize the website for easy deployment.
- **AWS EC2**: Cloud platform to host the static website.
- **AWS S3**: For static file hosting (optional).
- **GitHub**: Version control and collaboration.

## Local Development Setup

1. **Clone the repository**:
   ```bash
   git clone https://github.com/nvdpsingh23/Project-1-Part-2.git
   cd Project-1-Part-2
   ```

2. **Install dependencies** (if any) and start a local web server (optional):
   ```bash
   python3 -m http.server
   ```

3. Open `index.html` in your browser or go to `localhost:8000` after running the server.

## Building and Running the Docker Image

### Step 1: Build the Docker Image
Ensure Docker is installed on your local machine.

```bash
docker build -t my-static-website .
```

### Step 2: Run the Docker Container
```bash
docker run -d -p 8080:80 my-static-website
```

### Step 3: Access the Website
In your browser, go to `http://localhost:8080` to view the website running inside the Docker container.

## Deploying on AWS EC2

1. **Create an EC2 instance**: 
   - Choose Ubuntu or Amazon Linux.
   - Allow HTTP and HTTPS traffic by configuring the Security Group.

2. **Install Docker on EC2**:
   ```bash
   sudo apt update
   sudo apt install docker.io
   ```

3. **Transfer Docker Image to EC2**:
   You can either push your Docker image to DockerHub or copy it directly to the EC2 instance using `scp`.

4. **Run Docker on EC2**:
   ```bash
   docker run -d -p 80:80 my-static-website
   ```

5. **Access the Website**:
   Visit the EC2 public IP address or domain name to view the deployed website.

## Handling Persistence and IP Issues on EC2

- **Elastic IP**: Attach an Elastic IP to your EC2 instance to maintain a constant public IP.
- **Data Persistence**: Mount a volume in the Docker container to persist data:
   ```bash
   docker run -d -p 80:80 -v /host/directory:/container/directory my-static-website
   ```

## GitHub Repo Structure

- **`/docs`**: Documentation and project notes.
- **`/assets`**: Static assets like images and stylesheets.
- **`/Dockerfile`**: Docker configuration.
- **`/README.md`**: Project overview and setup instructions.

## Contributing

Feel free to fork this repository and contribute improvements. To submit changes, create a new pull request with a description of your changes.

## License

This project is licensed under the MIT License. See the [LICENSE](https://github.com/nvdpsingh23/Project-1-Part-2/blob/main/LICENSE) file for more details.
```