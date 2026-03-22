node {
    def mavenhome = tool name:"maven"
    
    stage("github"){
        git branch: 'main', url: 'https://github.com/Dineshvirat123/maven-webapp.git'
    }
    
    stage("maven"){
        sh "${mavenhome}/bin/mvn clean package"
    }
    
    stage("SonarQube"){
        sh "${mavenhome}/bin/mvn sonar:sonar"
    }
    
    stage("Nexus"){
        sh "${mavenhome}/bin/mvn deploy"
    }
    
    stage("Tomcat"){
        sh """
        curl -u admin:admin123 \
        --upload-file target/maven-web-application.war \
        "http://13.201.15.147:8080/manager/text/deploy?path=/maven-web-application&update=true"
        """
    }
}
