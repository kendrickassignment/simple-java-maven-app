
node {
    stage('Checkout') {
        checkout scm
    }

    stage('Build') {
        sh '''
            mvn -B -DskipTests clean package > build.log 2>&1 || {
                cat build.log
                exit 1
            }
            cat build.log
        '''
    }

    stage('Test') {
        sh '''
            mvn -B test > test.log 2>&1 || {
                cat test.log
                exit 1
            }
            cat test.log
        '''
    }

    stage('Archive') {
        sh 'cat build.log test.log > log.txt'
        archiveArtifacts artifacts: 'log.txt,target/*.jar',
                         fingerprint: true
    }

    stage('Manual Approval') {
        input message: 'Lanjutkan ke tahap Deploy?',
              ok: 'Proceed'
    }

    stage('Deploy') {
        withCredentials([
            sshUserPrivateKey(
                credentialsId: 'ec2-ssh-key',
                keyFileVariable: 'SSH_KEY',
                usernameVariable: 'SSH_USER'
            )
        ]) {
            sh '''
                set -eu

                REMOTE_HOST="32.237.95.138"
                APP_DIR="/home/ubuntu/java-app"

                ssh -i "$SSH_KEY" \
                    -o StrictHostKeyChecking=no \
                    -o UserKnownHostsFile=/dev/null \
                    "$SSH_USER@$REMOTE_HOST" \
                    "mkdir -p $APP_DIR/target"

                scp -i "$SSH_KEY" \
                    -o StrictHostKeyChecking=no \
                    -o UserKnownHostsFile=/dev/null \
                    Dockerfile \
                    "$SSH_USER@$REMOTE_HOST:$APP_DIR/"

                scp -i "$SSH_KEY" \
                    -o StrictHostKeyChecking=no \
                    -o UserKnownHostsFile=/dev/null \
                    target/my-app-1.0-SNAPSHOT.jar \
                    "$SSH_USER@$REMOTE_HOST:$APP_DIR/target/"

                ssh -i "$SSH_KEY" \
                    -o StrictHostKeyChecking=no \
                    -o UserKnownHostsFile=/dev/null \
                    "$SSH_USER@$REMOTE_HOST" \
                    "docker rm -f simple-java-maven-app >/dev/null 2>&1 || true; docker build -t simple-java-maven-app:latest $APP_DIR && docker run -d --name simple-java-maven-app -p 8080:8080 simple-java-maven-app:latest"

                echo "Application deployed. Waiting 60 seconds..."
                sleep 60

                ssh -i "$SSH_KEY" \
                    -o StrictHostKeyChecking=no \
                    -o UserKnownHostsFile=/dev/null \
                    "$SSH_USER@$REMOTE_HOST" \
                    "docker rm -f simple-java-maven-app"

                echo "Deployment test completed successfully."
            '''
        }
    }
}
