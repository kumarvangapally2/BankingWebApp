def deployBanking(String namespace) {
    sshPublisher(
        failOnError: true,
        publishers: [
            sshPublisherDesc(
                configName: 'Kubernetes',
                verbose: true,
                transfers: [
                    sshTransfer(
                        sourceFiles: 'bankingdeploy.yaml',
                        remoteDirectory: '.',
                        execTimeout: 240000,
                        execCommand: """
                            set -e
                            echo "Deploying to namespace: ${namespace}"
                            existing=\$(kubectl get namespace '${namespace}' --ignore-not-found -o name)
                            if [ -z "\$existing" ]; then
                                kubectl create namespace '${namespace}'
                            fi

                            kubectl -n '${namespace}' apply -f /home/devopsadmin/bankingdeploy.yaml
                            kubectl -n '${namespace}' rollout status deployment/bankingapp-deploy --timeout=180s
                            kubectl -n '${namespace}' get svc bankingapp-np-service
                        """
                    )
                ]
            )
        ]
    )
}
pipeline {
    
    agent {
        label 'slave1'
    }
        environment{
            JAVA_HOME = "/usr/lib/jvm/java-17-openjdk-amd64"
            PATH = "${JAVA_HOME}/bin:${env.PATH}"
            DOCKERHUB_CREDS=credentials('c365ed5e-5f61-44be-9fd2-4f31a041e395')
        }
    
    stages {
        stage('SCM_Checkout') {
            steps {
                echo 'Performing SCM Checkout'
                git 'https://github.com/kumarvangapally2/BankingWebApp.git'
            }
        }
        stage('Build the aritfact') {
            steps {
                echo 'Building the artifact'
                sh 'mvn clean package'
            }
            post{
               success{
                   echo "Application is packaged and artifact created"
                   mail bcc: '', body: 'Application is packaged and artifact created $BUILD_NUMBER', cc: '', from: 'kumarvangapally2@gmail.com', replyTo: '', subject: 'Application is packaged and artifact created', to: 'kumarvangapally2@gmail.com'
               }
               failure{
                   echo "Application is failed to package and create artifact"
                   mail bcc: '', body: 'Application is failed to package and create artifact $BUILD_NUMBER', cc: '', from: 'kumarvangapally2@gmail.com', replyTo: '', subject: 'Application is failed to package and create artifact', to: 'kumarvangapally2@gmail.com'
               }
        }
        }
        stage('Build the Docker Image') {
            steps {
                echo 'Docker Image build using Docker file and Artifact'
                sh 'docker build -t kumarvangapally2/devopsprojectimage:$BUILD_NUMBER .'
            }
            post{
               failure{
                   echo "Docker Image is failed to build"
                   mail bcc: '', body: 'Docker Image is failed to build $BUILD_NUMBER', cc: '', from: 'kumarvangapally2@gmail.com', replyTo: '', subject: 'Docker Image is failed to build', to: 'kumarvangapally2@gmail.com'
               }
           }
        }
        stage('Docker Login and Push') {
       steps {
        sh 'echo $DOCKERHUB_CREDS_PSW | docker login -u "$DOCKERHUB_CREDS_USR" --password-stdin && docker push kumarvangapally2/devopsprojectimage:$BUILD_NUMBER'
       }
            post{
               success{
                   echo "Image is successfully pushed"
                   mail bcc: '', body: 'Image Pushed to docker hub successfully $BUILD_NUMBER', cc: '', from: 'kumarvangapally2@gmail.com', replyTo: '', subject: 'Image Pushed to docker hub successfully', to: 'kumarvangapally2@gmail.com'
               }
           }
        }
       
        stage('Deploy to Test-Server'){
            steps{
                script{
                    deployBanking('test-server')
            }
    }
            post{
               failure{
                   echo "Pod is failed to deploy to test server"
                   mail bcc: '', body: 'Pod is failed to deploy to test server $BUILD_NUMBER', cc: '', from: 'kumarvangapally2@gmail.com', replyTo: '', subject: 'Pod is failed to deploy to test server', to: 'kumarvangapally2@gmail.com'
               }
           }
        }
         stage('Deploy to Prod-Server'){
            steps{
                script{
                    deployBanking('prod-server')
            }
    }
    post{
               failure{
                   echo "Pod is failed to deploy to prod server"
                   mail bcc: '', body: 'Pod is failed to deploy to prod server $BUILD_NUMBER', cc: '', from: 'kumarvangapally2@gmail.com', replyTo: '', subject: 'Pod is failed to deploy to prod server', to: 'kumarvangapally2@gmail.com'
               }
           }
    }
}}
