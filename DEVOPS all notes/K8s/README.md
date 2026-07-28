
# MY README FILE




## 🚀 About Me
I'm a DEVOPS engineer...


# Hi, I'm mayur! 👋


👩‍💻 I'm currently working on devops tools

🧠 I'm currently learning devops and aws integrations



## Documentation on GIT

#GIT COMMANDS

 1.To add a file

    git add .

 2.To commit a file 

    git commit -m "filename"

 3.To create a alias 

    git remote add origin (paste the repo link) 

 3.To push a file

    git push origin master

4.To clone the repo
  
    git clone (paste the link of repo)

5.To pull the obejct

    git pull origin master

6.To return the object from staging area
  
    git rm --cached (filename)
    git reset --(filename)

7.To revert file from local repository

    git revert (commit id)

8.To check the logs
 
    git log --oneline

9.To commit directly to local repo

    git commit -am "repo"    

10.To create a branch

    git branch newbranch

11.To enter into the branch

    git checkout (branch name)

12.To check the branch

    git branch

13.To check the aliases

    git remote
    git remote -v
    
14.To register a username

    git config --global user.name “name”


15.To register an email address for author

    git config --global user.email "mayur@123"    
    
  


















## TOPICS

## GIT ARCHITECTURE:-

   https://www.edureka.co/blog/wp-content/uploads/2016/11/Git-Architechture-Git-Tutorial-Edureka-2.png

working directory--------(git add)------>>staging area--------(git commit)------>>local repo-------(git push)---->>remote repo

## GIT conflicts:-
  1.when same file having different content in 
different branches,if you do merge,conflicts occurs.

  2.conflicts occurs when you merge branches.

# steps
  A.In master branch

    1.vim file
    2.git add .
    3.git commit -m "(message)"

  B.In newbranch 

    1.vim file
    2.git add .
    3.git commit -m "(message)"

  A.go to master branch

    1.git merge newbranch
    2.vim file
       set the file according to you


## GIT stashing:-
  1.suppose you are implementing a new feature for your product.your code is in progress and suddenly a customer escalution comes because of this,you have to keep aside your new feature work for few hours. 

2.you cannot commit your partial code and also cannot throw away your changes.so you need some temporary storage when you can store your partial changes and later on commit it.

3.to stach an item (only applies to modified files not new files)

## Steps
1.To stash an item
   
    git stash

2.To show stash items

    git stash list

3.To apply stash item

    git stash apply (stash @{0})

4.To poll stash items

    git stash pop stash @{0}

5.To clear the stash folder

    git stash clear

6.To pull our project/file from stash 

    git stash pop

    


  # Documentation on DOCKER

Docker is a platform as a service that uses the os-level virtualization to deliver the software packages called container.

## History

    1.it was first release in march 2013 and it is developed by solomon hykes and sebastian pahl
    2.it is a platform as a service model that uses os-level virtualization.
    3.whereas vm uses hardware level virtulization.

## what is docker architecture and container:-


    1.it is a open-source centralised platform designed to create,deploy and run application.
    2.docker uses container on host o.s to run applications.it allows applicatios to use the same linux kernal as a system on the host computer rather than creating a 
      whole virtual o.s
    3.we can install docker on any o.s but docker engine runs natively on linux distribution.
    4.docker written in 'go' language.
    5.docker is a tool that performs o.s level virtualization also known as containarization. 
    6.before docker,many users faces the problem that a particular code is running in developer system but not in users system.

## Advantages of docker



    1.no allocation of ram
    2.CI efficiency---docker enables you to build a container image and use that same image accross every step of the deployement process.
    3.less cost
    4.its a light weight
    5.it can run on physical hardware/virtual hardware or on cloud.
    6.you can re-use the image 
    7.it took very less time to create a container.
   
## Disadvantages of docker

  
    1.docker is not a good solution for application that requires rich GUI.
    2.difficult to manage large amount of container
    3.docker does not provide cross platform compatibility means if an application is designed to run in a docker container on windows that it cant run on linux or 
     vice-versa.
    4.docker is suitable when the development o.s and testing o.s same.if the o.s is different,we should use VM.
    5.no solution for data recovery and backup.


# DOCKER ARCHITECTURE

https://www.whizlabs.com/blog/wp-content/uploads/2021/09/Docker-Architecture.png

Developer------->>dockerfile---------(build)-------->>image-------(Run)-------->>container-------(change tag)-------->>dockerhub

## COMMANDS

1.To pull the image
  
    docker pull (httpd)

2.To check the images

    docker images
    docker image ls    

2.To run the container

    docker run -d (httpd)

3.To run the container and give them a manual port

    docker run -d -p 80:80 --name (name) (image id/image name)

4.To run the container and give them a random port

    docker run -d -P --name (name) (image id/image name)

5.To enter into the container
  
    docker exec -it (container id) /bin/bash
    docker attach (container id)

6.To pull the image and run the container and enter into the container

    docker run -it (httpd) /bin/bash

7.To check the container

    docker ps 
    docker ps -a

8.To kill the container
 
    docker kill (container id)

9.To stop the container

    docker stop (container id)

10.To stop all the containers

    docker stop $(docker ps -aq)

11.To start the container

    docker start (container id)

12.To kill all the existed container

    docker rm $(docker ps -aq)
    docker container prune 
    docker container prune -f

13.To remove the images

    docker rmi (image ID)
    docker rmi $(docker image -aq)
    
14.To get the full info of container

    docker inspect (container id)

15.To check container working or not

    curl (ip of container)

16.To search the image

    docker search (image name)

17.To remove all the docker networks

    docker network prune -f

18.To remove all docker volumes

    docker volume prune

19.To remove the docker volume

    docker volume remove (volume name)

20.where...

    it----------insert and terminal
    rm ---------remove
    P-----------to give random port to container
    p-----------to give manual port to container
    d-----------detach

# RUN THE CONTAINERS

  ## Create a httpd container:-
      1.docker pull (httpd)
      2.docker run -d -P --name httpd1 httpd
      3.docker ps 
      4.docker inspect (container ID)
      5.curl (IP of container)
      6.Then copy the public IP of ec2 and check the container 
          (public IP):(random port) -----------not found
      7.Then add the random port in the security group 
      8.Then again check 
          (public IP):(random port)


  ## create a nginx container:-
     1.docker pull nginx
     2.docker run -d -p 8080:80 --name nginxserver nginx
     3.docker ps
     4.docker inspect (contianer ID)
     5.(public ip):8080
     6.Then add the 8080 port in the security group 
     7.Then again check 
      (public IP):(random port)

  if suppose you have to add index.html page

     1.create a index.html page
     2.docker cp ./index.html (container ID):/usr/share/nginx/html
     3.(public IP):8080



 ## Create a tomcat container and give them a manual port:-

     1.docker pull tomcat
     2.docker run -d -p 8080:8080 --name tomcat1 tomcat
     3.docker ps
     4.docker inspect (container ID)
     5.curl (IP of container)
     6.then check on browser
        (public IP):(8080)
     7.then add these port into security group --(8080)
     8.then it works
     9.To resolve these issue of not found 
    10.go to the container
         docker exec -it (container ID) bash
    11.ls webapps.dist/
    12.then move all the file of webapps.dist in webapps
        (mv ./host-manager/  examples/  docs/  manager/  ROOT/  ./webapps) or (mv ./webapps.dist/* ./webapps/)
    13.then chech on browser 
        (Public IP):(8080)


  ## Create a container but we have not give the message like (it works)
    1.docker pull httpd
    2.docker run -d -p 80:80 --name mayur_container (httpd)
    3.docker ps
    4.docker inspect (container ID)
    5.curl (container IP)
        (it works)
    6.we hava to change these message
    7.yum install vim -y
    8.vim index.html
        [<h1> welcome to cloudblitz </h1>]
        [<h2> Hello world </h2>]
    9.docker ps
    10.docker cp ./index.html (container ID):/usr/local/apache2/htdocs/index.html
    11.docker inspect (container ID)
    12.curl (container IP)
        welcome to cloudblitz
        Hello world
    13.(public IP):(80)  


 # PERSISTANT VOLUME

 ## How to create a persistant volume:-


    1.docker volume create hostname
    2.docker volume ls
           or
    3.ls /var/lib/docker/ -------------------------to see about docker info/files
    4.ls /var/lib/docker/volumes/  ----------------to see all the volumes 


 ## How to create manual directory and assign it as volume

    1.mkdir volume
    2.docker run -d -v volume:/var/lib/httpd --name httpdvolume httpd
                      (source) (destination)
    3.ls /var/lib/docker/volume/
    4.docker inspect (container ID) 
    5.check the volume that you assign


## Create a manual volume and assign to a mysql container

    1.docker run -d -e MYSQL_ROOT_PASSWORD=admin123 -v mydata:/var/lib/mysql --name mysql2 mysql
    2.docker ps 
    3.ls /var/lib/docker/volume/
    4.docker exec -it (container ID) bash
    5.mysql -u root -padmin123
    6.show databases;
    7.create database student_data;
    8.use student_data;
    9.create table student_info (name varchar(10),roll_no int,status varchar(10));
    10.describe student_info;
    11.insert into student_info values ('user1',100,'fail');
    12.insert into student_info values ('user2',101,'pass');
    13.insert into student_info values ('user3',102,'fail');
    14.select * from student_info;
    15.select * from student_info where status='fail';
    16.control + D
    17.then you can check in ls /var/lib/docker/volumes/

# DOCKER FILE:-
     it is a test document that contains all the commands a user could call on command line to assembles an image.


## Dockerfile-1:-(HTTPD)

    1.create a server
    2.install docker (yum install docker -y)
    3.then install git (yum install git -y)
    4.then go to the vscode and create a dockerfile
    5.run these script to create a httpd image
   
          FROM httpd:2.4
          COPY index.html /usr/local/apache2/htdocs/

    6.get a new terminal on vscode
    7.git add .
    8.git commit -m "httpd"
    9.git push origin master

    10.go to server
    11.yum install git -y
    12.git init .
    13.git clone (copy code of repo)
    14.ls
    15.cd (directory)
    15.create index.html file (vim index.html) and add data---- <h1> hey cloudblitz </h1>
    16.cat Dockerfile
    17.docker build -t httpd .
    18.docker images
    19.docker run -d -p 8080:80 --name httpd1 (image ID)
    20.docker ps

    21.then push image on dockerhub
    22.docker login on server
    23.docker tag (httpd) (mayurpandit25/student):latest
    24.docker push mayurpandit25/student:latest

-----------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Dockerfile-2:-(TOMCAT)

    1.create a server
    2.then go to visual code (VS) and create a file (Dockerfile)
    3.run these script
   
      FROM centos:7
      RUN  yum install java-openjdk -y
      ADD  https://dlcdn.apache.org/tomcat/tomcat-8/v8.5.88/bin/apache-tomcat-8.5.88.tar.gz ./
      RUN tar -xzf /apache-tomcat-8.5.88.tar.gz -C /opt
      WORKDIR /opt/apache-tomcat-8.5.88
      RUN ls /opt/apache-tomcat-8.5.88/
      CMD ["/opt/apache-tomcat-8.5.88/bin/catalina.sh","run"]

    4.git add .
    5.git commit -m "dockerfile"
    6.git log --oneline
    7.git push origin master

    8.go to server
    9.yum install git -y
    10.git init
    11.git clone (copy code of repo)
    12.ls
    13.cd (directory)
    14.cat dockerfile
    15.docker build -t tomcat .
    16.docker images
    17.docker run -d -p 8080:8080 --name web1 (image ID)
    18.docker ps

    19.go to dockerhub
    20.create a account

    21.go to server
    22.change the tags
       docker tag tomcat (mayurpandit25/devops-b5):latest
    23.docker images
    24.docker login
    25.docker push mayurpandit25/devops-b5:latest

-----------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Dockerfile-3:-(TOMCAT)

    1.create a server
    2.then go to visual code (VS) and create a file (Dockerfile)
    3.run these script

     FROM centos:7
     RUN  yum install java-openjdk -y
     ADD  https://dlcdn.apache.org/tomcat/tomcat-8/v8.5.88/bin/apache-tomcat-8.5.88.tar.gz .
     RUN tar -xzf /apache-tomcat-8.5.88.tar.gz -C /opt
     WORKDIR /opt/apache-tomcat-8.5.88/
     COPY student.war /opt/apache-tomcat-8.5.88/webapps
     CMD ["/opt/apache-tomcat-8.5.88/bin/catalina.sh","run"]
     ENTRYPOINT ["/opt/apache-tomcat-8.5.88/bin/catalina.sh","run"]

    4.git add .
    5.git commit -m "dockerfile"
    6.git log --oneline
    7.git push origin master

    8.go to serverr  
    9.yum install git -y
    10.git init
    11.git clone (copy code of repo)
    12.ls
    13.cd devops
    14.cat dockerfile
    15.curl -O https://s3-us-west-2.amazonaws.com/studentapi-cit/student.war
    16.docker build -t web1:v2 .
    17.docker images
    18.docker run -d -p 8080:8080 --name mayur web1:v2
    19.docker ps

    20.go to server
    21.docker tag web1:v2 mayurpandit25/devops-b5:newest
    22.docker login
    23.docker push  mayurpandit25/devops-b5:newest

-----------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Dockerfile:-4-(NGINX)

    1.create a folder in DESKTOP (nginx)
    2.then go to vscode
    3.and open nginx folder in vscode
    4.create a (Dockerfile)
   
      FROM nginx:latest
      COPY . /usr/share/nginx/html 

    4.git init .
    5.git add .
    6.git commit -m "dockerfile"
    7.git push origin master
    8.git pull origin master

    9.then go to web and search free html template
    10.download one template and extract all files in nginx folder

    11.docker ps
    12.docker images
    13.docker build -t nginx . --------------------------------------for building image
    14.docker images
    15.docker run -d -p 8080:80 --name nginx1 nginx -----------------for running the container

    16.localhost:8080 -----------------------------------------------hit these to check nginx working or not

# DOCKER-COMPOSE.YAML:-

    Docker Compose is a tool that was developed to help define and share multi-container applications. With Compose, we can create a YAML file to define the services
    and with a single command, can spin everything up or tear it all down.
                                           or
    it is a service that launch multiple containers at the same time

## docker-compose.yaml file:-1

    1.create a instance
    2.create file on vscode

    version: '3'
    services:
        webserver:
          image: mayurpandit25/devops-b5:newwest
          ports:
            - 8081:8080
        appserver:
          image: httpd
          ports:
            - 80:80
        dbserver:
          image: mysql
          ports:
           - 3306:3306
        environment:
           - MYSQL_ROOT_PASSWORD=admin123

    3.git add .
    4.git commit -m "dockercompose.yml"
    5.git push origin master

    6.go to server
    7.git clone (paste the link of repo)
    8.cd (directory)
    9.docker compose up

----------------------------------------------------------------------------------------------------------------------------------------------------------------------

## docker-compose.yml:-2

    version: '3.9'
    services:
      nginx-server:
        image: nginx:latest  
        ports:
          - "80:80"  
       volumes:
          - ./nginx-config:/etc/nginx/conf.d  ------------------------Mount a local directory containing Nginx configuration files
          - ./nginx-html:/usr/share/nginx/html  ----------------------Mount a local directory containing static website files
       restart: always  -------------------------------------------- Always restart the container if it stops for any reason

----------------------------------------------------------------------------------------------------------------------------------------------------------------------

## docker-compose.yml:-3---nginx

    version: '3.9'
    services:
      nginx:
        image: nginx:latest
        ports:
         - "8081:80" 
      volumes:
         - ./nginx-config:/etc/nginx/conf.d  
      depends_on:
         - database

      database:
        image: mysql:latest 
        environment:
         - MYSQL_ROOT_PASSWORD=your_root_password  
         - MYSQL_DATABASE=your_database_name      
      volumes:
         - ./database-data:/var/lib/mysql       

----------------------------------------------------------------------------------------------------------------------------------------------------------------------

## docker-compose.yml:-3--tomcat

    version: '3.9'
    services:
      tomcat:
        image: tomcat:latest
        ports:
         - "8080:8080"  
      volumes:
         - ./webapps:/usr/local/tomcat/webapps  
      environment:
         - JAVA_OPTS=-Xmx512m 
 
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------

## docker-compose.yml:-4-----To run all the containers

    version: '3.9'
    services:
       httpd:
         image: httpd:latest
         ports:
          - "80:80" 
         volumes:
          - ./httpd-config:/usr/local/apache2/conf  

       tomcat:
         image: tomcat:latest
         ports:
          - "8080:8080"  
         volumes:
          - ./webapps:/usr/local/tomcat/webapps 
         environment:
          - JAVA_OPTS=-Xmx512m  

       nginx:
         image: nginx:latest
         ports:
          - "8000:80"  
         volumes:
          - ./nginx-config:/etc/nginx/conf.d  

       mysql:
         image: mysql:latest
         ports:
          - "3306:3306"  
         environment:
          - MYSQL_ROOT_PASSWORD=your_root_password  
         volumes:
          - ./mysql-data:/var/lib/mysql 
## Demo

Insert gif or link to demo

