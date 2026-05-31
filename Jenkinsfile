pipeline{
    agent any

    environment{
        dockerhub_user = "tejasambi"
    }

    parameters {
        string(
            name: 'app_name',
            defaultValue: 'devops',
            description: 'Enter app name'
        )
    }

    tools {
        maven 'maven3'
    }

    options {
        buildDiscarder(logRotator(artifactDaysToKeepStr: '', artifactNumToKeepStr: '', daysToKeepStr: '30', numToKeepStr: '3'))
    }

    stages{
        stage('clean the workspace'){
            steps{
                cleanWs()
            }
        }
        stage('checkout the repo'){
            steps{
                checkout scmGit(branches: [[name: '*/master']], extensions: [], userRemoteConfigs: [[url: 'https://github.com/tejasambi04/java-sonar-docker-project.git']])
            }
        }
        stage('Compiling the code'){
            steps{
                sh 'mvn clean compile'
            }
        }
        stage('test cases'){
            steps{
                sh 'mvn test'
            }
        }
        stage('Running sonarqube analysis'){
            steps{
                withSonarQubeEnv('SONAR_SERVER') {
                    sh '''
                      mvn sonar:sonar \
                     -Dsonar.projectKey=petclinic \
                     -Dsonar.projectName=petclinic 
                    '''
                }
            }
        }
        stage('check quality gates'){
            steps{
                timeout(time: 2 , unit: 'MINUTES'){
                waitForQualityGate abortPipeline: true
                }
            }
        }
        stage('Package application'){
            steps{
                sh 'mvn package -DskipTests'
                echo "Packagdging completed"
            }
        }
        stage('Building docker image'){
            steps{
                sh "docker build --no-cache -t ${dockerhub_user}/${params.app_name}:${BUILD_NUMBER} ."
                echo "Image creation done ${dockerhub_user}/${params.app_name}:${BUILD_NUMBER}"
            }
        }
        stage('Image push to registry'){
            steps{
                 
                withCredentials([usernamePassword(
                credentialsId: 'dockerhub_cred',
                usernameVariable: 'DOCKER_USER',
                passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh "echo $DOCKER_PASS | docker login -u $DOCKER_USER --password-stdin"

                    sh "docker push ${dockerhub_user}/${params.app_name}:${BUILD_NUMBER}"

                    sh "docker logout"
                }
            }
        }
    }

    post{
        always{
            echo "pipline execution completed"
        }
        success{
            echo "Build and deployment successful"
            emailext(
                to: 'tejasambi2212@gmail.com',
                subject: "Build Successful: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                body: "The build ${env.JOB_NAME} #${env.BUILD_NUMBER} was successful. Check the details at ${env.BUILD_URL}"
            )
        }
        failure{
            emailext(
                to: 'tejasambi2212@gmail.com',
                subject: "Build Failed: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                body: "The build ${env.JOB_NAME} #${env.BUILD_NUMBER} failed. Check the details at ${env.BUILD_URL}"
            )
        }
        unstable{
            echo "Build is unstable"
        }
         changed{
            echo "Build status changed"
        }
    }
}
