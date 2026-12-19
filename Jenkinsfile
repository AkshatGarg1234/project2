pipeline{
	agent any
	stages{
		stage("Fetch Code"){
			steps{
				git branch:'main',url: 'https://github.com/AkshatGarg1234/project2.git'
			}
		}
		stage("Build Docker Image"){
			steps{
				sh 'docker build -t akshat471/project2:${BUILD_NUMBER} .'
			}
		}
		stage("Login to Docker Hub"){
			steps{
				script {
                   			 withCredentials([usernamePassword(credentialsId: 'docker_cred', passwordVariable: 'DOCKER_PASSWORD', usernameVariable: 'DOCKER_USERNAME')]) {
                       			 sh 'echo "${DOCKER_PASSWORD}" | docker login -u "${DOCKER_USERNAME}" --password-stdin'
                   		 	}
				}
			}
		}
		stage("Push image to minikube"){
			steps{
			sh 'docker push akshat471/project2:${BUILD_NUMBER}'
			}
		}
		stage("Update Image"){
			steps{
			   sh 'kubectl set image deployment proj2 httpd=akshat471/project2:${BUILD_NUMBER}'
			}
		}
	}
}
