-----------------DRAFT--------------

### Prerequisite:
* PuTTy and PuTTyGen is installed (Windows)

### Steps:

1. In project source folder, run command: `gradlew bootRepackage`. This will create `motive-0.0.1-SNAPSHOT.jar` file under `<project_root>/build/libs`
1. In AWS, select `Elastic Beanstalk` and `Create Application`.
1. Select platform as `Java` and upload `motive-0.0.1-SNAPSHOT.jar` file. (application.properties having mongoDB host=localhost and port=27017)
1. Click Configure More Options -> Software and add `SERVER_PORT` with value `5000` to environment variables.
1. Finish.
1. After the environment is created, you can view the home page at this point by clicking the URL in application environment page. e.g.: Elastic Beanstalk -> motive -> Motive-env

Now we need to configure MongoDB in EC2 instance: 
1. First we need to SSH to EC2 instance of Elastic Beanstalk. In AWS, go to EC2 -> Network & Security
   1. EC2 -> Network & Security -> Security Groups -> Select Environment's security group -> Edit inbound rules -> add custom TCP with port 22 
   1. Create new `Key Pair`. This wil download `.pem` file.
1. Go back to Elastic Beanstalk and select environment. Click Configuration -> Instances. Add existing key pair that has just been created.

Save private key to local:
1. Open PuTTyGen
2. Load public key pair (.pem file)
3. Save private key with extension .ppk.

SSH to EC2 instance:
1. Open PuTTy
2. Go to EC2 instance and copy IPv4 Public IP address.
3. Connect to IP address. Before connecting, select Connection -> SSH-> Auth from left panel and import .ppk file. 
4. user name is `ec2-user`.

Install MongoDB to EC2. EC2 have Amazon Linux AMI running on it.
1. Add MongoDB repo:
   Create /etc/yum.repos.d/mongodb-org-3.0.repo file with `nano /etc/yum.repos.d/mongodb-org-3.0.repo`
2. Paste the following and save:

```$xslt
[mongodb-org-3.0]
name=MongoDB Repository
baseurl=https://repo.mongodb.org/yum/amazon/2013.03/mongodb-org/3.0/x86_64/
gpgcheck=0
enabled=1
```
3. Install MongoDB with command `sudo yum install -y mongodb-org`
4. Start MongoDB with `sudo service mongod start`
5. Check status with `sudo service mongod status`

Now you can request API with all endpoints.
