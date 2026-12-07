node {
    stage('Clone repository') {
        git credentialsId: 'github_access_token', url: 'https://github.com/jyjk7319-byte/jenkins-mydiary-msa.git'
    }

    stage('Build image') {
       dockerImage = docker.build("jyjk7317/mydiary-front:2.0")
    }

    stage('Push image') {
        withDockerRegistry([ credentialsId: "docker-access", url: "" ]) {
        dockerImage.push()
        }
    }
}

