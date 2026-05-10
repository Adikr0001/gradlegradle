pipeline {
agent any
stages {
stage('Clone Repository') {
steps {
git branch:'main',url:'https://github.com/Adikr0001/gradlegradle.git'
}
}
stage('Check Gradle Version') {
steps { sh './gradlew -version' }
}
stage('Build Project') {
steps { sh './gradlew build' }
}
stage('Run Tests') {
steps { sh './gradlew test' }
}
stage('Run Application') {
steps { sh './gradlew run' }
}
stage('Custom Task') {
steps { sh './gradlew display' }
}
stage('Custom Message') {
steps {
echo 'Gradle Jenkins Pipeline Executed Successfully!'
}
}
}
post {
success { echo 'BUILD SUCCESSFUL' }
failure { echo 'BUILD FAILED' }
always { echo 'Pipeline execution finished.' }
}
}
