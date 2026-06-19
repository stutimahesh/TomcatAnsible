pipeline{
  agent any
  environment {
    LANG='en_US.UTF-8'
    LC_ALL='en_US.UTF-8'
  }
  tools{
    maven 'Maven'
  }
  stages{
    stage('Checkout'){
      steps{
        git branch: 'master',
        url: 'https://github.com/stutimahesh/TomcatAnsible.git'
      }
    }
    stage('Build'){
      steps{
        sh 'mvn clean package'
      }
    }
    stage('Archive'){
     steps{
       archiveArtifacts artifacts: 'target/*.war' , fingerprint:true
     }
    }
    stage('Run'){
      steps{
       sh 'ansible-playbook playbook.yml -i host.ini'
      }
    }
  }
  post{
    success{
     echo 'Success'
    }
    failure{
     echo 'failure'
    }
  }
}
