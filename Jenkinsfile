pipeline {
    agent {
        label 'build'
    }

    options {
        timestamps()
    }

    triggers {
        pollSCM('H/5 * * * *')
    }

    environment {
        GAR_IMAGE = 'me-central1-docker.pkg.dev/devops-517418/petclinic/spring-petclinic'
    }

    stages {

        stage('Build and Test') {
            steps {
                sh './mvnw -B clean verify'
            }
        }

        stage('Build and Push Image') {
            steps {
                withCredentials([
                    file(
                        credentialsId: 'gcp-ar-sa-key',
                        variable: 'GCP_KEY_FILE'
                    )
                ]) {
                    sh '''
                        set +x
                        set -eu

                        export CLOUDSDK_CONFIG=$(mktemp -d)
                        export DOCKER_CONFIG=$(mktemp -d)

                        cleanup() {
                            docker logout https://me-central1-docker.pkg.dev \
                                >/dev/null 2>&1 || true
                            rm -rf "$CLOUDSDK_CONFIG" "$DOCKER_CONFIG"
                        }

                        trap cleanup EXIT

                        IMAGE_TAG=$(git rev-parse --short=12 HEAD)
                        IMAGE="${GAR_IMAGE}:${IMAGE_TAG}"

                        ./mvnw -B -DskipTests \
                          "-Dspring-boot.build-image.imageName=${IMAGE}" \
                          spring-boot:build-image

                        gcloud auth activate-service-account \
                          jenkins-push@devops-517418.iam.gserviceaccount.com \
                          --key-file="$GCP_KEY_FILE" \
                          --project=devops-517418 \
                          --quiet

                        ACCESS_TOKEN=$(gcloud auth print-access-token)

                        printf '%s' "$ACCESS_TOKEN" | docker login \
                          --username oauth2accesstoken \
                          --password-stdin \
                          https://me-central1-docker.pkg.dev

                        unset ACCESS_TOKEN

                        docker push "$IMAGE"

                        echo "Image published successfully: $IMAGE"
                    '''
                }
            }
        }
    }
}
