pipeline{
agent any 
tools{
gradle 'Gradle'
jdk 'JDK'
}
stages{
stage('CheckOut'){
steps{
git branch: 'master' , url:'http://github.com/TATIKONDASOWMYA/GradleTest.git'
}
}
stage('Build'){
steps{
sh 'gradle build'
}
}
stage('Test'){
steps{
sh 'gradle test'
}
}
stage('Run'){
steps{
sh 'gradle run'
sh 'gradle Hello'
}
}
}
post{
success{
echo "Build and Deployment Successful"
}
failure{
echo "Build Failed"
}
}
}
