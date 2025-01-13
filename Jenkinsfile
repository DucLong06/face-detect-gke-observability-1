pipeline {
    agent any
    
    options{
        // Max number of build logs to keep and days to keep
        buildDiscarder(logRotator(numToKeepStr: '5', daysToKeepStr: '5'))
        // Enable timestamp at each job in the pipeline
        timestamps()
    }
    
    environment{
        registry = 'longhd06/face-detection'
        registryCredential = 'dockerhub'
    }
    
    stages {
        stage('Test') {
            steps {
                sh '''
                    # Add your test commands here
                    echo 'Running tests...'
                '''
            }
        }

        stage('Build') {
            steps {
                dir('app') {
                    script {
                        echo 'Building image for deployment..'
                        // Clean up old images first
                        sh "docker rmi -f ${registry}:$BUILD_NUMBER || true"
                        sh "docker rmi -f ${registry}:latest || true"
                        
                        dockerImage = docker.build registry + ":$BUILD_NUMBER"
                        
                        echo 'Pushing image to dockerhub..'
                        docker.withRegistry( '', registryCredential ) {
                            dockerImage.push()
                            dockerImage.push('latest')
                        }
                    }
                }
            }
        }

        stage('Deploy') {
            agent {
                kubernetes {
                    containerTemplate {
                        name 'helm'
                        image 'longhd06/jenkins-docker-helm:latest'
                        alwaysPullImage true
                    }
                }
            }
            steps {
                dir('app'){
                    script {
                        container('helm') {
                            // Force delete old pods to ensure new image is pulled
                            sh """
                                kubectl delete pods -n model-serving -l app=face-detection || true
                                helm upgrade --install face-detection ./deployments/face-detection \
                                    --namespace model-serving \
                                    --set image.pullPolicy=Always \
                                    --set image.tag=${BUILD_NUMBER}
                            """
                        }
                    }
                }
            }
        }
    }
    
    post {
        always {
            // Clean up local Docker images
            sh "docker rmi -f ${registry}:$BUILD_NUMBER || true"
            sh "docker rmi -f ${registry}:latest || true"
        }
    }
}