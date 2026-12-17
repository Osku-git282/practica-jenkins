pipeline {
    agent any
    options {
        skipDefaultCheckout()        // las descargas se hacen en el stage 1
    }
    triggers {
        pollSCM('* * * * *')        // mira los repos de GitHub cada minuto
    }
    environment {
        REPO_CODIGO = 'https://github.com/Osku-git282/vtt-codigo.git'
        IMAGEN      = 'vtt'
        CONTENEDOR  = 'vtt-web'
        IP_VM       = 'localhost'
    }
    stages {
        stage('1. Descargar nueva versión') {
            steps {
                deleteDir()
                dir('config') { checkout scm }   // este repo: Jenkinsfile + k8s/
                dir('vtt')    { git branch: 'main', url: "${REPO_CODIGO}" }
                dir('vtt')    { sh 'git log -1 --oneline' }
            }
        }
        stage('Construir imagen') {
            steps {
                dir('vtt') { sh 'docker build -t $IMAGEN:$BUILD_NUMBER -t $IMAGEN:latest .' }
            }
        }
        stage('2. Detener y retirar contenedores') {
            steps {
                sh 'docker stop $CONTENEDOR || true'
                sh 'docker rm $CONTENEDOR || true'
            }
        }
        stage('3a. Levantar contenedor') {
            steps {
                sh 'docker run -d --name $CONTENEDOR -p 8272:8272 -e EXTERNALURL=http://$IP_VM:8272 $IMAGEN:latest'
            }
        }
        stage('3b. Desplegar en Kubernetes') {
            steps {
                sh 'kubectl apply -f config/k8s/'
                sh 'kubectl set image deployment/vtt vtt=$IMAGEN:$BUILD_NUMBER'
                sh 'kubectl rollout status deployment/vtt --timeout=300s'
                sh 'kubectl get pods -l app=vtt -o wide'
            }
        }
        stage('Verificar y limpiar') {
            steps {
                sh '''
                  for url in http://localhost:8272 http://localhost:30080; do
                    ok=0
                    for i in $(seq 1 20); do
                      if curl -sf $url > /dev/null; then ok=1; break; fi
                      sleep 3
                    done
                    [ $ok -eq 1 ] && echo "OK: $url" || { echo "FALLA: $url"; exit 1; }
                  done
                '''
                sh 'docker image prune -f'
            }
        }
        stage('Versión 2 de la automatización') {
            steps {
                echo 'Este stage se ha añadido con un commit al Jenkinsfile'
            }
        }
    }
}
