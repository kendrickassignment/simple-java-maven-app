node {
    stage('Checkout') {
        checkout scm
    }

    stage('Build') {
        sh 'mvn -B -DskipTests clean package'
    }

    stage('Test') {
        sh 'mvn -B test'
    }

    stage('Archive') {
        writeFile file: 'log.txt', text: """Java Maven CI Pipeline
Repository: kendrickassignment/simple-java-maven-app
Build: SUCCESS
Test: SUCCESS
Java: 21
Maven: 3.9.9
"""

        archiveArtifacts artifacts: 'log.txt,target/*.jar', fingerprint: true
    }
}
