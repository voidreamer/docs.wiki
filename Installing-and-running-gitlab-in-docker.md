1. Install Docker
2. Download and run the gitlab image:
```
docker run -d --name gitlab -p 80:80 -p 443:443 gitlab/gitlab-ce
```
This automatically looks for the image and runs it

```
> docker ps

CONTAINER ID   IMAGE              COMMAND             CREATED          STATUS                            PORTS                                              NAMES
e189a6a260f1   gitlab/gitlab-ce   "/assets/wrapper"   21 seconds ago   Up 9 seconds (health: starting)   0.0.0.0:80->80/tcp, 22/tcp, 0.0.0.0:443->443/tcp   gitlab
```

3. Reset root password in the docker instance
```
gitlab-rake "gitlab:password:reset"
```
This will prompt a password reset input, choose `root` as user

4. login into gitlab using the new password and user `root`
- Check your ip adress: `ipconfig` in windows, to see your local ip address or `ip a` on linux
- In a browser, go to that adress, login as root and admin your gitlab `http:\\x.x.x.x\users/sign_in
- You can do the same by doing `http:\\localhost`, but we want the ip in case you have more than one computers on the same network trying to access the local server


5. Clone a repo:
```
git clone http://x.x.x.x/explosiveProgrammers/testProject.git

```
