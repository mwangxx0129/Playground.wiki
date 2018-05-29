Docker cheat sheet
# 1.  Issues:
Enviornment Variables
Port Setup??
Tony give ConvMind organization dockerHub account 
Dockerize FlowBot
Dockerize convqa

# 1.  Manually deploy from Docker Hub
ssh root@121.41.21.26
XinHzlh2020s
docker pull mwangxx/flowsite
docker run -p 49160:80 -d mwangxx/flowsite
so, the web app run at: 121.41.21.26:49160

# 1.  Dev upload image to Docker hub
docker build -t mwangxx/flowsite .
docker images (get docker ImageID)
docker tag 7bea763eb2ed mwangxx/flowsite:version
docker push mwangxx/flowsite
# 1.  Stop all containers
docker stop $(docker ps -aq)

# 1.  Delete all containers
docker rm $(docker ps -a -q)

# 1.  Delete all images
docker rmi mwangxx/flowsite
docker rmi $(docker images -q)

# 1.  Run on different containers with same image
docker run -d --name MyContainer1 7bea763eb2ed
docker run -d --name MyContainer2 7bea763eb2ed
docker run --name MyContainer3 <same image id>

# 1.  Restart docker
service docker restart





# 1.  docker 批量删除无用的容器或镜像
# 1. # 1.  删除异常停止的docker容器
docker rm `docker ps -a | grep Exited | awk '{print $1}'`   
# 1. # 1.  删除名称或标签为none的镜像
docker rmi -f  `docker images | grep '<none>' | awk '{print $3}'`  



# 1.  Docker Hub
https://hub.docker.com/r/mwangxx


# 1.  Captainduckduck 彻底删除
原链接 https://github.com/githubsaturn/captainduckduck/issues/12
docker service rm $(docker service ls -q)
docker swarm leave --force
