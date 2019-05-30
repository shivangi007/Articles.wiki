Not a lot of googling will tell you that mysql 5.6 and mysql 5.7 are no good for each other in the same machine. However, we need to figure things out as developers and one can only have so many machines, so here is a way to use docker to minimize the pain a little bit. 

If you're in a situation like me, where you have mysql 5.6 (or another version) and you can't get rid of it for purposes unknown, here is an easier way to have mysql 5.7 running in your machine without disturbing anything else.
 
Below are the two commands we run to pull and run our container from your local terminal(I am using v5.7.24):
`docker pull mysql/mysql-server:5.7`
`docker run -p 3307:3306 --name=mysql04 -e MYSQL_ROOT_PASSWORD=root -e MYSQL_ROOT_HOST='%' -d mysql/mysql-server:5.7`

you will get a container that will be running your Mysql 5.7 and to connect to it locally from your machine, use the following command:
`mysql -h localhost -P 3307 --protocol=tcp -u root -p`
Good to know commands and facts about what we did:
`MYSQL_ROOT_HOST='%'` allows me to contact my docker container from anywhere, this is a hack though. The proper way of doing it is to run the container, get the logs from the following command:
`docker logs mysql04`
this will give you a password that you will need later on.
Run the following command to log into the mysql server:
`docker exec -it mysql04 mysql -uroot -p`
use the password from the earlier step when prompted. and change it to whatever you like once you login using the following query.
`ALTER USER 'root'@'localhost' IDENTIFIED BY 'newpassword';`
 
you are now in the mysql console of your container and you can use it parallely with another mysql on your local machine without touching any setting.

For me however, when i tried to connect my mysql client(datagrip) to this container, it was timing out. Which is why I added the ` MYSQL_ROOT_HOST='%'` parameter when I run my mysql 5.7 image and then opened the port for my Datagrip to access the container. Now I have a datagrip instance which is running mysql 5.7 and a mysql workbench instance which is running mysql 5.6

and life is not a can of config worms :)