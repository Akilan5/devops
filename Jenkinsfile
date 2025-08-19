pipeline {
  agent any
  environment {
    AWS_REGION = credentials('aws-region') // or set value directly e.g. 'ap-south-1'
    AWS_ACCESS_KEY_ID = credentials('aws-access-key-id')
    AWS_SECRET_ACCESS_KEY = credentials('aws-secret-access-key')
    ECR_ACCOUNT_ID = credentials('aws-account-id')
    ECR_REPO_NAME = 'devops-nodejs-e2e'
    EKS_CLUSTER_NAME = 'demo-eks'
    // SonarQube
    SONARQUBE_ENV = 'sonarqube-server' // name configured in Jenkins "Configure System"
    // Docker image tag
    IMAGE_TAG = "${env.BUILD_NUMBER}"
  }
  options { timestamps() }
  stages {
    stage('Checkout') {
      steps {
        checkout scm
      }
    }

    stage('Node.js Build & Test') {
      steps {
        dir('app') {
          sh 'node -v || true'
          sh 'npm ci'
          sh 'npm test || true'
        }
      }
      post { always { junit allowEmptyResults: true, testResults: 'app/junit*.xml' } }
    }

    stage('SonarQube Scan') {
      steps {
        withSonarQubeEnv("${SONARQUBE_ENV}") {
          sh '''
          export PATH=$PATH:/opt/sonar-scanner/bin || true
          sonar-scanner \
            -Dsonar.projectKey=devops-nodejs-e2e \
            -Dsonar.sources=app \
            -Dsonar.javascript.lcov.reportPaths=coverage/lcov.info || true
          '''
        }
      }
    }

    stage('Build Docker Image') {
      steps {
        script {
          sh '''
          ACCOUNT=${ECR_ACCOUNT_ID}
          REGION=${AWS_REGION}
          REPO=${ECR_REPO_NAME}
          TAG=${IMAGE_TAG}
          aws ecr get-login-password --region $REGION | docker login --username AWS --password-stdin ${ACCOUNT}.dkr.ecr.${REGION}.amazonaws.com
          docker build -t $REPO:latest ./app
          docker tag $REPO:latest ${ACCOUNT}.dkr.ecr.${REGION}.amazonaws.com/$REPO:$TAG
          docker push ${ACCOUNT}.dkr.ecr.${REGION}.amazonaws.com/$REPO:$TAG
          '''
        }
      }
    }

    stage('Deploy to EKS') {
      steps {
        sh '''
        aws eks update-kubeconfig --region ${AWS_REGION} --name ${EKS_CLUSTER_NAME}
        kubectl create namespace demo --dry-run=client -o yaml | kubectl apply -f -
        sed "s|IMAGE_PLACEHOLDER|${ECR_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com/${ECR_REPO_NAME}:${IMAGE_TAG}|" k8s/deployment.yaml | kubectl apply -n demo -f -
        kubectl apply -n demo -f k8s/service.yaml
        '''
      }
    }
  }
}
