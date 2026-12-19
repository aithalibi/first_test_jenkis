pipeline {
    agent any

    parameters {
        string(name: 'IMAGE_NAME', defaultValue: 'aithalibi/pov-java-app', description: 'Image Docker a construire')
        string(name: 'IMAGE_TAG', defaultValue: 'latest', description: 'Tag de l image (latest, v1, ...)')
        string(name: 'CONTAINER_NAME', defaultValue: 'test-pov-java', description: 'Nom du conteneur de deploiement')
        string(name: 'CONTAINER_PORT', defaultValue: '8585', description: 'Port hote du conteneur (le conteneur ecoute sur 8282)')
        booleanParam(name: 'PUSH_IMAGE', defaultValue: false, description: 'Pousser l image vers le registry local')
        string(name: 'REGISTRY_URL', defaultValue: 'localhost:5000', description: 'URL du registry local')
        booleanParam(name: 'DEPLOY', defaultValue: true, description: 'Deployer le conteneur apres construction')
    }

    environment {
        APP_DIR = "${WORKSPACE}\\POV-JAVA"
        // Le TEMP systeme (utilise par Docker Desktop) est plein : on utilise le workdir de Jenkins.
        DOCKER_CONFIG = "${WORKSPACE}\\.docker"
        DOCKER_TMPDIR = "${WORKSPACE}\\.docker-tmp"
    }

    stages {
        stage('Checkout') {
            steps {
                script {
                    if (fileExists("${env.APP_DIR}\\pom.xml") && fileExists("${env.APP_DIR}\\Dockerfile")) {
                        echo "Sources deja presentes dans ${env.APP_DIR} (build local)"
                    } else {
                        git branch: 'main', url: 'https://github.com/aithalibi/first_test_jenkis.git'
                    }
                }
            }
        }

        stage('Build & Tests Maven') {
            steps {
                dir('POV-JAVA') {
                    // On utilise le Maven installe sur l'agent (le plugin pipeline-maven n est pas installe)
                    bat 'mvn -B -ntp clean package'
                }
            }
            post {
                always {
                    junit allowEmptyResults: true, testResults: 'POV-JAVA/target/surefire-reports/*.xml'
                }
            }
        }

        stage('Image Docker') {
            steps {
                script {
                    env.FULL_IMAGE = "${params.IMAGE_NAME}:${params.IMAGE_TAG}"
                    if (!fileExists(env.DOCKER_CONFIG)) {
                        bat """mkdir "${env.DOCKER_CONFIG}" "${env.DOCKER_TMPDIR}" """
                    }
                    bat 'docker version --format "Docker {{.Server.Version}}"'
                    dir('POV-JAVA') {
                        bat """docker build -t "${env.FULL_IMAGE}" --label git.commit=${env.GIT_COMMIT} ."""
                    }
                    bat """docker image inspect "${env.FULL_IMAGE}" --format "{{.Id}}" > image.id"""
                    archiveArtifacts artifacts: 'image.id', allowEmptyArchive: true
                }
            }
        }

        stage('Push registry') {
            when { expression { return params.PUSH_IMAGE } }
            steps {
                script {
                    env.REGISTRY_REF = "${params.REGISTRY_URL}/${params.IMAGE_NAME}:${params.IMAGE_TAG}"
                    bat """docker tag "${env.FULL_IMAGE}" "${env.REGISTRY_REF}" """
                    bat """docker push "${env.REGISTRY_REF}" """
                }
            }
        }

        stage('Deploiement') {
            when { expression { return params.DEPLOY } }
            steps {
                script {
                    def name = params.CONTAINER_NAME
                    def hostPort = params.CONTAINER_PORT
                    bat """docker rm -f ${name} >NUL 2>&1 || exit /b 0"""
                    bat """docker run -d --name ${name} --restart unless-stopped -p ${hostPort}:8282 "${env.FULL_IMAGE}" """
                    // Attente du demarrage effectif de Spring Boot avant de valider l etape
                    // Le \ avant $ evite l interpolation Groovy des variables PowerShell
                    bat """powershell -NoProfile -Command "\$ok=0; for(\$i=0;\$i -lt 30;\$i++){ try { \$r=Invoke-WebRequest 'http://localhost:${hostPort}/' -UseBasicParsing -TimeoutSec 2; if(\$r.StatusCode -eq 200){ \$ok=1; break } } catch {} ; Start-Sleep 2 }; if(\$ok -eq 0){ exit 1 }" """
                    echo "Application disponible sur http://localhost:${hostPort}"
                }
            }
        }
    }

    post {
        success {
            echo "Build ${env.BUILD_NUMBER} reussi : ${params.IMAGE_NAME}:${params.IMAGE_TAG}"
        }
        failure {
            bat """docker logs --tail 50 ${params.CONTAINER_NAME} || exit /b 0"""
        }
    }
}
