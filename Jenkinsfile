pipeline {
  agent any

  tools{
        jdk 'jdk17'
        maven 'maven3'
    }
  // environment { 
  //   registry = "devaraj74/democicd" 
  //   registryCredential = 'dockerhub' 
  // }

  stages {

   

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', changelog: false, credentialsId: 'Git-cred', poll: false, url: 'https://github.com/NMIT-1NT23CS074/Devops-pipeline.git'
            }
        }
        
         stage('COMPILE') {
            steps {
                sh "mvn clean compile -DskipTests=true"
            }
        }

    stage('Stage II: Code Coverage') {
      steps {
        echo "Running Code Coverage ..."
        sh "mvn jacoco:report"
      }
    }

    stage('Stage III: SCA') {
      steps { 
        echo "Running Software Composition Analysis using OWASP Dependency-Check ..."
        sh "mvn org.owasp:dependency-check-maven:check"
      }
    }

    stage('Stage IV: SAST') {
      steps { 
        echo "Running Static application security testing using SonarQube Scanner ..."
        withSonarQubeEnv('mysonarqube') {
          sh '''
          mvn sonar:sonar \
          -Dsonar.coverage.jacoco.xmlReportPaths=target/site/jacoco/jacoco.xml \
          -Dsonar.dependencyCheck.jsonReportPath=target/dependency-check-report.json \
          -Dsonar.dependencyCheck.htmlReportPath=target/dependency-check-report.html \
          -Dsonar.projectName=demodevsecops
          '''
        }
      }
    }

    stage('Stage V: QualityGates') {
      steps { 
        echo "Running Quality Gates to verify the code quality"
        script {
          timeout(time: 2, unit: 'MINUTES') {
            def qg = waitForQualityGate()
            if (qg.status != 'OK') {
              error "Pipeline aborted due to quality gate failure: ${qg.status}"
            }
          }
        }
      }
    }
   
    stage('Stage VI: Build Image') {
      steps { 
        echo "Build Docker Image"
        script {
          docker.withRegistry('', registryCredential) { 
            def myImage = docker.build("${registry}:latest")
            myImage.push()
          }
        }
      }
    }
        
    stage('Stage VII: Scan Image') {
      steps { 
        echo "Scanning Image for Vulnerabilities"
        sh "trivy image --scanners vuln --offline-scan ${registry}:latest > trivyresults.txt"
      }
    }
          
    stage('Stage VIII: Smoke Test') {
      steps { 
        echo "Smoke Test the Image"
        sh "docker run -d --name smokerun -p 8080:8080 ${registry}:latest"
        sh "sleep 90; ./check.sh"
        sh "docker rm --force smokerun"
      }
    }

  }
}
