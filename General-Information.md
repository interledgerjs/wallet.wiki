# Quickstart Guide

## Prerequisites: 
nodejs, typscript, docker, docker-compose, mysql. 

## To run via docker:

1. Configure the environmental variables in *docker-compose.yml*.
1. Run *npm run docker-run*. 
1. API requests can be sent to *0.0.0.0:3000*. 
1. To get the first admin token, login in at *0.0.0.0:3000/post/token* with the following JSON { "userName": "admin", "pssword": "admin" }. 

## To run locally:

1. After downloading the project, rename *sample.env* to *.env*.
1. Configure the options in *.env*. 
1. Run *npm install*.
1. Run *npm run watch-node*. 
1. API requests can be sent to *127.0.0.1:3000*. 
1. To get the first admin token, login in at *127.0.0.1:3000/post/token* with the following JSON { "userName": "admin", "pssword": "admin" }. 

# Knex Guide

## To run locally: