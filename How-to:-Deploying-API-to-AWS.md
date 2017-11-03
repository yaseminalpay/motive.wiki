-----------------DRAFT--------------

1. In project source folder, run command: `gradlew bootRepackage`. This will create `motive-0.0.1-SNAPSHOT.jar` file under `<project_root>/build/libs`
1. EC2 -> Network & Security -> Create new key pair
1. Go to AWS -> Elastic Beanstalk and create environment.
1. Select Java with Web Server. Upload `motive-0.0.1-SNAPSHOT.jar` file. (application.properties having mongoDB host=localhost and port=27017)
1. Click Advanced Options -> Software and add `SERVER_PORT` with value `5000` to environment variables.
