# **Ansible Project**

This repository contains an Ansible-based automation setup for deploying a web application and installing Docker on target servers. 
The project is structured using standard Ansible best practices, including roles, inventories, playbooks, and group variables.

## **Features**
- Automated Docker installation
- Application deployment role
- Clean and modular Ansible role structure
- Support for multiple environments (dev/prod)
- Easy-to-run playbooks

## **Technologies Used**
- Ansible (Automation)
- YAML (Configuration)
- Linux Ubuntu / SSH (Target hosts)
- Docker 

## Requirements
- Ansible
- Python 3.x
- Local environment capable of running automation tasks

## **Running the Playbooks**
### Run Main Automation
ansible-playbook playbook.yaml --ask-become-pass

## Ongoing Work: Personal Notes App

I am currently developing a Personal Notes Application using:
#### Backend
- FastAPI
- Python

#### Frontend
- HTML / CSS
- React.js
- JavaScript
- DevOps
- Docker
- Docker Compose

The goal of this application is to build a full-stack notes management system with a clean UI, scalable backend, and containerized environment suitable for local development or deployment.

## Notes
The project follows a modular role-based structure.
