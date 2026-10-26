---

<img src="https://cdn.nlark.com/yuque/0/2022/jpeg/12816677/1647416440904-8e994aaa-4353-48eb-8f05-d423ea5cfe10.jpeg" width="171.60000610351562" title="" crop="0,0,1,1" id="JYpyY" class="ne-image">







| **RK Docker Image Import **<br/>**Guide** | |
| :---: | --- |
| | |








**<font style="color:#531DAB;">Shenzhen Industio Intelligence Technology Co., Ltd.</font>**

[www.industio.cn ](http://www.industio.cn)









---

**Document Revision History**

| <font style="color:rgb(15, 17, 21);">Version</font> | <font style="color:rgb(15, 17, 21);">PCBA Version</font> | <font style="color:rgb(15, 17, 21);">Revision Content</font> | <font style="color:rgb(15, 17, 21);">Revised by</font> | <font style="color:rgb(15, 17, 21);">Reviewed by</font> | <font style="color:rgb(15, 17, 21);">Date</font> |
| :---: | :---: | :---: | :---: | :---: | :---: |
| V1.0 | V1D | <font style="color:rgb(15, 17, 21);">Document created</font> | LY | IDO | 2026/10/21 |


# <font style="color:rgb(15, 17, 21);">Image Download</font>
```plain
Download path TBD
```

# <font style="color:rgb(15, 17, 21);">Procedure</font>
## <font style="color:rgb(15, 17, 21);">Import the Image</font>
```shell
docker load -i /PATH/docker_rk_latest_260811.tar
```

## <font style="color:rgb(15, 17, 21);">Recreate the User Working Directory (Readable by Regular Users)</font>
```shell
mkdir -p /home/$USER/work
chmod 755 /home/$USER/work
```

## <font style="color:rgb(15, 17, 21);">Create a Container and Map the Working Directory to rk's Home Directory</font>
```shell
docker run -dit --name rk \
  --user 1000:1000 \
  --group-add sudo \
  -v /home/$USER/work/:/home/rk/work \
  docker_rk:latest
```

<font style="color:rgb(15, 17, 21);">Notes</font><font style="color:rgb(15, 17, 21);">：</font>

+ <font style="color:rgb(15, 17, 21);">The host working directory </font>`<font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">/home/$USER/work</font>`<font style="color:rgb(15, 17, 21);"> is mapped to </font>`<font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">/home/rk/work</font>`<font style="color:rgb(15, 17, 21);"> inside the container (under the rk user's home directory).</font>
+ `<font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">--user 1000:1000</font>`<font style="color:rgb(15, 17, 21);"> corresponds to </font>`<font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">rk</font>`<font style="color:rgb(15, 17, 21);"> (UID 1000) inside the container and matches </font>`<font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">$USER</font>`<font style="color:rgb(15, 17, 21);"> (UID 1000) on the host, so the mounted directory naturally has consistent read/write permissions.</font>
+ `<font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">-dit</font>`<font style="color:rgb(15, 17, 21);"> keeps the container running resident in the background (as an interactive </font>`<font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">/bin/bash</font>`<font style="color:rgb(15, 17, 21);"> container).</font>

## <font style="color:rgb(15, 17, 21);">Reset the </font>`<font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">root</font>`<font style="color:rgb(15, 17, 21);"> and </font>`<font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">rk</font>`<font style="color:rgb(15, 17, 21);"> passwords to </font>`<font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">123456</font>`.
```shell
docker exec -u 0 rk bash -c 'echo "root:123456" | chpasswd; echo "rk:123456" | chpasswd'
```

## <font style="color:rgb(15, 17, 21);"> Persist the password changes to the image (</font>`<font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">docker commit</font>`<font style="color:rgb(15, 17, 21);">).</font>
```shell
docker commit -m "reset rk & root password to 123456" -c 'USER linux01' rk docker_rk:latest
```

<font style="color:rgb(15, 17, 21);">Set the default passwords for the rk and root users to 123456.</font>

## <font style="color:rgb(15, 17, 21);">6. Recreate the Container from the Persisted Image and Clean Up Dangling Old Images.</font>
```shell
docker rm -f rk
docker run -dit --name rk --user 1000:1000 --group-add sudo -v /home/$USER/work/:/home/rk/work docker_rk:latest
docker exec -it rk bash
```

---

# <font style="color:rgb(15, 17, 21);">Import the SDK</font>
<font style="color:rgb(15, 17, 21);">Place the SDK in the host directory </font>`<font style="color:rgb(15, 17, 21);background-color:rgb(235, 238, 242);">/home/$USER/work/</font>`<font style="color:rgb(15, 17, 21);">; then you can start the Docker container and compile the image.  
</font><font style="color:rgb(15, 17, 21);">For the image compilation tutorial, refer to <IDO-EVB3506-V1 EVB Linux Development Guide.pdf>.</font>

## <font style="color:rgb(15, 17, 21);">常用命令</font>
```shell
# Enter the container (as root)
docker exec -it rk bash

# Enter the container (as rk, UID 1000)
docker exec -it -u 1000:1000 rk bash

# Start / stop / restart the container
docker start rk
docker stop rk
docker restart rk

# View containers and images
docker ps -a --filter name=^rk$
docker images

# Recreate the container from the image if needed (passwords are already persisted in the image)
docker run -dit --name rk --user 1000:1000 --group-add sudo \
  -v /home/$USER/work/:/home/rk/work \
  docker_rk:latest
```


