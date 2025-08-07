# Terraform Docker Container Provisioning

This project demonstrates how to use Terraform to provision a local Docker container using the Docker provider. The objective is to implement Infrastructure as Code (IaC) by automating the creation, inspection, and destruction of a Docker container running the latest Nginx image.

## Tools Used

- Terraform
- Docker

## Project Files

- `main.tf` – Terraform configuration file to pull the Nginx image and run a container
- `terraform-full-execution.log` – Output of `terraform init`, `terraform plan`, `terraform apply`, `terraform state list`, `terraform destroy`
- `README.md` – Project documentation

## How to Run This Project

Ensure Docker is installed and running on your system.

Open your terminal or command prompt, navigate to the project directory, and run the following commands:

- `terraform init`
- `terraform plan`
- `terraform apply -auto-approve`

- `terraform destroy -auto-approve` (to destroy everything)


You can verify that the Nginx container is running by opening `http://localhost:8080` in your browser after applying the configuration. The container exposes internal port 80 to external port 8080 on your local machine.

## Docker Provider Host Configuration

For Windows:

provider "docker" {
host = "npipe:////./pipe/docker\_engine"
}


For Linux/macOS:

provider "docker" {
host = "unix:///var/run/docker.sock"
}



## Deliverables

- Terraform configuration file (`main.tf`)
- Execution logs (`terraform-full-execution.log`)
- README file (`README.md`)
