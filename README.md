# Student Information System

## Description
A web app with log in, account creation, password reset, a dashboard, attendance (time in and out), class schedule, student records (add, search, edit, delete) and settings.
This is a demonstration: accounts and records are saved in each browser and are not secure. Do not use real passwords.

Demo account: `admin` / `admin123` (security answer: `green`)

## Technologies
HTML, CSS, JavaScript, Nginx, Docker

## Run with Docker
    docker build -t my-application .
    docker run -d -p 8080:80 --name my-container my-application

Then open http://localhost:8080
