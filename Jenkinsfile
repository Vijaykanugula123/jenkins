pipeline {
    agent any
    environment {
            DOCKER_REGISTRY = "clientweuacrdev"
            dockerImage = ''
            registryUrl = "clientweuacrdev.azurecr.io"
            REG_CRED = credentials('ACR')
            client1_webhook_url = credentials('client1_webhook_url')
            urlPar = JOB_NAME.split('/', 2)
            buildURL = "$BUILD_URL"
            newBuildURL = buildURL.replace("job/${urlPar[0]}", "blue/organizations/jenkins/${urlPar[0]}")
    }
    stages {
        stage('Deployment For Dev') {
            when {
                anyOf { branch "${env.client1_be_dev_branch}" }
            }
            stages {
                stage('Checking Git commit') {
                    steps {
                        AbortBuildIfCommitMsgIsNotForBuild()
                    }
                }
                stage('Cloning FE and BE code') {
                    steps{
                        CloningBeFeCode("${env.client1_be_dev_branch}")               
                    }
                }
                stage('Build and Push Docker Image') {
                    steps {
                        dir ('client1-fe') {
                        BuidAndPublish("${DOCKER_IMAGE_FE}")   
                        }   
                        dir ('client1-be') {
                        BuidAndPublish("${DOCKER_IMAGE_BE}")    
                        }
                    }
                }
                stage('Deploying service') {
                    steps {
                        dir ('client1-fe') {
                            DeployAksCluster('client1-fe','client1-fe','client1-dev',"$registryUrl/${DOCKER_IMAGE_FE}")
                        }
                        dir ('client1-be') {
                            DeployAksCluster('client1-be','client1-be','client1-dev',"$registryUrl/${DOCKER_IMAGE_BE}")
                        }
                    }
                }
                stage('Commiting to Github') {
                    steps {
                        sh 'rm -rf client1-be'
                        withCredentials([gitUsernamePassword(credentialsId: 'github', gitToolName: 'git-tool')]) {
                            dir ('client1-fe') {
                                sh 'git config --local user.email "jenkins@3sc.ai"'
                                sh 'git commit -am "Updated version number from BE"'
                                sh "git push origin ${env.client1_be_dev_branch}"
                            }
                       
                        }
                    }
                }
                
            }
            post {
                success {
                    SlackNoitficationSuccess('Dev')
                }
                failure {
                    SlackNoitficationFailure('Dev')
                }
            }
        }

        stage('Deployment For Demo') {
            when {
                anyOf { branch "${env.client1_be_demo_branch}" }
            }
            stages {
                stage('Checking Git commit') {
                    steps {
                        AbortBuildIfCommitMsgIsNotForBuild()
                    }
                }
                stage('Cloning FE and BE code') {
                    steps{
                        CloningBeFeCode("${env.client1_be_demo_branch}")               
                    }
                }
                stage('Build and Push Docker Image') {
                    steps {
                        dir ('client1-fe') {
                        BuidAndPublish("${DOCKER_IMAGE_FE}")   
                        }   
                        dir ('client1-be') {
                        BuidAndPublish("${DOCKER_IMAGE_BE}")    
                        }
                    }
                }
                stage('Deploying service') {
                    steps {
                        dir ('client1-fe') {
                            DeployAksCluster('client1-fe','client1-fe','client1-demo',"$registryUrl/${DOCKER_IMAGE_FE}")
                        }
                        dir ('client1-be') {
                            DeployAksCluster('client1-be','client1-be','client1-demo',"$registryUrl/${DOCKER_IMAGE_BE}")
                        }
                    }
                }
                stage('Commiting to Github') {
                    steps {
                        sh 'rm -rf client1-be'
                        withCredentials([gitUsernamePassword(credentialsId: 'github', gitToolName: 'git-tool')]) {
                            dir ('client1-fe') {
                                sh 'git config --local user.email "jenkins@3sc.ai"'
                                sh 'git commit -am "Updated version number from BE"'
                                sh "git push origin ${env.client1_be_demo_branch}"
                            }
                       
                        }
                    }
                }
            }
            post {
                success {
                    SlackNoitficationSuccess('Dev')
                }
                failure {
                    SlackNoitficationFailure('Dev')
                }
            }
        }

        stage('Deployment For Staging') {
            when {
                anyOf { branch "${env.client1_be_stag_branch}" }
            }
            stages {
                stage('Checking Git commit') {
                    steps {
                        AbortBuildIfCommitMsgIsNotForBuild()
                    }
                }
                stage('Cloning FE and BE code') {
                    steps{
                        CloningBeFeCode("${env.client1_be_stag_branch}")               
                    }
                }
                stage('Build and Push Docker Image') {
                    steps {
                        dir ('client1-fe') {
                        BuidAndPublish("${DOCKER_IMAGE_FE}")   
                        }   
                        dir ('client1-be') {
                        BuidAndPublish("${DOCKER_IMAGE_BE}")    
                        }
                    }
                }
                stage('Deploying service') {
                    steps {
                        dir ('client1-fe') {
                            DeployAksCluster('client1-fe','client1-fe','client1-staging',"$registryUrl/${DOCKER_IMAGE_FE}")
                        }
                        dir ('client1-be') {
                            DeployAksCluster('client1-be','client1-be','client1-staging',"$registryUrl/${DOCKER_IMAGE_BE}")
                        }
                    }
                }
                stage('Commiting to Github') {
                    steps {
                        sh 'rm -rf client1-be'
                        withCredentials([gitUsernamePassword(credentialsId: 'github', gitToolName: 'git-tool')]) {
                            dir ('client1-fe') {
                                sh 'git config --local user.email "jenkins@3sc.ai"'
                                sh 'git commit -am "Updated version number from BE"'
                                sh "git push origin ${env.client1_be_stag_branch}"
                            }
                       
                        }
                    }
                }
            }
            post {
                success {
                    SlackNoitficationSuccess('Staging')
                }
                failure {
                    SlackNoitficationFailure('Staging')
                }
            }
        }
         
    }
    post {
        always {
            cleanWs()
            sh 'ls'
            sh """echo "Cleaned Up Workspace For Project"  """
        }
    }              
}

def AbortBuildIfCommitMsgIsNotForBuild() {
    script {
        sh 'git log -1 --oneline > git-message'
        env.gitMessage = sh( script: "cat git-message", returnStdout: true).trim()
        env.authorName = sh(script: "git show -s --pretty=%an", returnStdout: true).trim()
        env.authorID = sh(script: "git show -s --pretty=%ae", returnStdout: true).trim()

        lastCommitMessage = sh(script: "git show -s --format=%s", returnStdout: true).trim()
        if (lastCommitMessage != null && 
            !lastCommitMessage.toString().contains('code_reviewed_build_image')) {
            currentBuild.result = 'ABORTED'
            error("Stopping build, Not triggered by the build commit")
        }
    }
}

def CloningBeFeCode (CODE_BRANCH) {
    script{
        sh 'rm -rf *'

        sh 'rm client1-fe -rf; mkdir  client1-fe'
        dir ('client1-fe') {
        git branch: "${CODE_BRANCH}",
            credentialsId: 'github',
            url: 'https://github.com/sSSupplyChain/client1-FE.git'
        
        CURRENT_VERSION=sh(script : "cat package.json | grep version | head -1 | awk -F:  '{print \$2}'  | sed 's/[\",]//g'", returnStdout: true).trim()
        NEW_VERSION=sh(script : "echo $CURRENT_VERSION | awk -F. -v OFS=. 'NF==1{print ++\$NF}; NF>1{if(length(\$NF+1)>length(\$NF))\$(NF-1)++; \$NF=sprintf(\"%0*d\", length(\$NF), (\$NF+1)%(10^length(\$NF))); print}'", returnStdout: true).trim()
        DOCKER_IMAGE_FE="$DOCKER_REGISTRY/$GIT_BRANCH/client1-fe:${NEW_VERSION}"
        DOCKER_IMAGE_BE="$DOCKER_REGISTRY/$GIT_BRANCH/client1-be:${NEW_VERSION}"    
        sh "sed -i '1,/\"version\": \"${CURRENT_VERSION}\"/s/\"version\": \"${CURRENT_VERSION}\"/\"version\": \"${NEW_VERSION}\"/' package.json"
        }
        
        sh 'rm client1-be -rf; mkdir  client1-be'
        dir ('client1-be') {
        git branch: "${CODE_BRANCH}",
            credentialsId: 'github',
            url: 'https://github.com/sSSupplyChain/client1-BE.git'
        }
    }
}

def BuidAndPublish (DOCKER_IMAGE) {
    script {

        dockerImage = docker.build( "$DOCKER_IMAGE", "-f Dockerfile .")
        docker.withRegistry( "http://${registryUrl}", 'ACR' ) {
            dockerImage.push()
        }
    }
}
 
def DeployAksCluster (DEPLOYMENTNAME, CONTAINERNAME, NAMESPACE, IMAGENAME) {
    script {
        docker.withRegistry( "http://${registryUrl}", 'ACR' ) {
            withCredentials([string(credentialsId: 'AKS_APPLICATION_ID', variable: 'AKS_APPLICATION_ID'),string(credentialsId: 'AKS_APPLICATION_SECERT', variable: 'AKS_APPLICATION_SECERT'),string(credentialsId: 'AKS_CLUSTER_SUB', variable: 'AKS_CLUSTER_SUB'),string(credentialsId: 'AKS_RESOURCE_GROUP', variable: 'AKS_RESOURCE_GROUP'),string(credentialsId: 'AKS_CLUSTER_NAME', variable: 'AKS_CLUSTER_NAME'),string(credentialsId: 'AZURE_TENANT_ID', variable: 'AZURE_TENANT_ID')]) { 
            sh "docker run -d --name aks_client1 -e AKS_APPLICATION_ID='${AKS_APPLICATION_ID}' -e AKS_APPLICATION_SECERT='${AKS_APPLICATION_SECERT}' -e AKS_CLUSTER_SUB='${AKS_CLUSTER_SUB}' -e AKS_RESOURCE_GROUP='${AKS_RESOURCE_GROUP}' -e AKS_CLUSTER_NAME='${AKS_CLUSTER_NAME}' -e AZURE_TENANT_ID='${AZURE_TENANT_ID}' '${AKS_CLI_IMAGE}'"
            sh "sleep 30"
            sh "./aks_deployment/deploy_script.sh ${DEPLOYMENTNAME} ${CONTAINERNAME} ${NAMESPACE} ${IMAGENAME}"
            }
        }
    }
}

def SlackNoitficationSuccess(ENV) {
    script {
        newBuildURL = newBuildURL.replace("job", "detail")
        newBuildURL = newBuildURL.replace("%252F","%2F")
    }
    office365ConnectorSend webhookUrl: "${client1_webhook_url}",
    color: '#00FF00',
    message: 'BF and FE Application has been deployed',
    status: 'Success',
    factDefinitions: [[name: "Commit", template: "${env.gitMessage}"],
                     [name: "Commit Author Details", template: "Github ID: ${env.authorName}, Github EmailId: ${env.authorID}"],
                     [name: "Enviroment", template: "${ENV} Enviroment"],
                     [name: "Jenkins Pipeline URL", template: "[JENKINS]($newBuildURL)"]]
}

def SlackNoitficationFailure(ENV) {
    office365ConnectorSend webhookUrl: "${client1_webhook_url}",
    color: '#FF0000',
    message: 'Build has been failed check logs in jenkins',
    status: 'Failed',
    factDefinitions: [[name: "Commit", template: "${env.gitMessage}"],
                     [name: "Commit Author Details", template: "Github ID: ${env.authorName}, Github EmailId: ${env.authorID}"],
                     [name: "Enviroment", template: "${ENV} Enviroment"]]
}
