pipeline {
  agent any
  stages {
    stage('Build') {
      steps {
        echo 'build completed'
        retry(count: 3) {
          sh 'efdfgdfgsf'
        }

      }
    }

    stage('Tests') {
      parallel {
        stage('Test1') {
          steps {
            echo 'test1 completed'
          }
        }

        stage('Test2') {
          steps {
            echo 'test2 completed'
          }
        }

      }
    }

    stage('Deploy') {
      steps {
        echo 'deployment completed'
        input(message: 'Are you sure?', ok: 'Yes, I am.')
      }
    }

    stage('Notify for new build') {
      steps {
        echo 'new build copleted'
        input(message: 'confirm', ok: 'yes')
      }
    }

    stage('Deploy2') {
      steps {
        echo 'deploy2 completed'
      }
    }

  }
}