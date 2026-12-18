// CloudBlocks 샘플 파이프라인
// Jenkins와 같은 EC2 안에서 Docker 이미지를 만들고, 80번 포트로 앱을 다시 띄워요.
pipeline {
  agent any

  stages {
    stage('Build') {
      steps {
        sh 'docker build -t cloudblocks-app:${BUILD_NUMBER} .'
      }
    }

    stage('Deploy') {
      steps {
        sh '''
          docker rm -f cloudblocks-app || true
          docker run -d --name cloudblocks-app --restart unless-stopped -p 80:80 cloudblocks-app:${BUILD_NUMBER}
        '''
      }
    }
  }
}
