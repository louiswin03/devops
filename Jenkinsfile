pipeline { agent any tools { maven "M2_HOME" jdk "JAVA_HOME" } stages { stage('Checkout') { steps { git branch: 'main', url: 'https://github.com/louiswin03/devops.git' } } stage('Build') { steps { sh "mvn clean package -Dmaven.test.skip=true" } } } }
GitHub - BederSaad/devops
Contribute to BederSaad/devops development by creating an account on GitHub.
 
