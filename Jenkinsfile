pipeline{
  agent any
      stages{
        stage('Checkout Source Code'){
          steps{
            echo 'Pulling code from Git repoitory...'
            checkout scm
          }
        }
        stage('Build and Execute Script'){
          steps{
            echo 'Running first.py...'
            bat '"C:\\Users\\j\\AppData\\Local\\Programs\\Python\\Python310\\python.exe" first.py'
          }
        }
        stage('Code Stability Check'){
          steps{
            echo 'Verifying pipeline execution...'
            bat 'echo "Python script executed successfully!"'
          }
        }
      }
  post{
    success{
      echo 'SUCCESS:CI Pipeline completed successfully!'
    }
    failure{
      echo 'FAILURE:CI Pipeline failed'
    }
  }
}  
