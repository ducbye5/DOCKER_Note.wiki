- remove all images : 
```
docker rmi $(docker images -a -q)
```
- stop all containers : 
```
docker stop $(docker ps -a -q)
```
- remove all containers : 
```
docker rm $(docker ps -a -q)
```
- remove all volumns : 
```
docker system prune -a -f --volumes
```
- thống kê tiêu thụ tài nguyên:
``` 
docker stats
```
- create db postgres docker: 
``` 
docker exec -it store psql -U postgres -c 'CREATE DATABASE customname;'
``` 

- [Tài liệu](https://www.digitalocean.com/community/tutorials/how-to-remove-docker-images-containers-and-volumes#removing-docker-images)

