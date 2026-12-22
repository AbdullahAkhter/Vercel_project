pipeline{
    agent any
    environment{
        variable_token= credentials("vercel_token")
    }
    stages{
        stage("install"){
            steps{
                bat "npm install"
            }
        }
        stage("Build"){
            steps{
                bat "npm run build"
            }
        }
        stage("Deploy"){
            steps{
                bat "npx vercel --prod --yes --token= %vercel_token%"
            }
        }
    }
}