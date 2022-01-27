## Pipeline
Pipeline supports two syntaxes,
1) Declarative Pipeline (introduced in Pipeline 2.5
2) Scripted Pipeline

Both can be defined either using web UI or with a Jenkinsfile.

but it’s generally considered a best practice to create a Jenkinsfile and check the file into the source control repository like git. 

## Creating a Jenkinsfile

a Jenkinsfile is a text file that contains the definition of a Jenkins Pipeline and stored into source control tool like git. 

## example 

pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Building..'
            }
        }
        stage('Test') {
            steps {
                echo 'Testing..'
            }
        }
        stage('Deploy') {
            steps {
                echo 'Deploying....'
            }
        }
    }
}