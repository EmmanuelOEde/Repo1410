node('built-in') 
{
    stage('Continuous Download_Loans') 
	{
    git 'https://github.com/yankils/hello-world.git'
	}
    stage('Continuous Build_Loans') 
	{
    sh label: '', script: 'mvn package'
	}
}
