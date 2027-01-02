pipeline{
    agent { label 'agent-node-aws' }
    environment{
        NODE_ENV ='production'
        AWS_DEFAULT_REGION = 'ap-south-1' 
    }
    stages{

        stage('Chekout'){
            steps{
                checkout scm
            }
        }

        stage('Install Prerequisites'){
          steps{
            sh 'npm ci'
          }
        }

        stage('Init Env'){
          steps{
            sh 'cp .env.production_non_sensitive .env.production'
          }
        }

        stage('Build Code'){
          steps{
            sh 'npm run build'
          }
        }
        stage('Deploy'){
          steps{
            withCredentials([
              [$class: 'AmazonWebServicesCredentialsBinding',
                credentialsId: 'creds-aws'],

                string(
                  credentialsId: 'S3_BUCKET_NAME',
                  variable: "BUCKET_NAME"),

                string(
                  credentialsId: 'CLOUDFRONT_DISTRIBUTION_ID',
                  variable: 'DIST_ID'
                )
            ]){
              //upload files to s3
              sh 'aws s3 sync build/ s3://${BUCKET_NAME} --delete'
              
              //Invalidate cloudfront cache
              sh '''
                aws cloudfront create-invalidation \
                  --distribution-id ${DIST_ID} \
                  --paths "/*"
              '''
            }
          }
        }
      }

      post{
        success{
          echo "Pipeline Succeeded..!"
        }
      }
  }