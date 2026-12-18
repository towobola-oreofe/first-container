cat >> README.md << 'EOF'
# Your First Container
Hands-on lab covering docker run, the container lifecycle, port mapping, logs, and exec.
understanding on more ways docker is used in containerisation.

# Challenges Faced
trouble in understanding more complex commands.

# Objective achieved
I ran alpine to print a message and exit, then started an nginx container named web in detached mode. I mapped host port 8080 to container port 80, so I could access the web server at http://localhost:8080. I inspected its logs, opened a shell, and practiced stopping, starting, restarting, and removing the container.

# Runtime environment
Docker Desktop

# Governance and cleanup 
I used the official Nginx image for this demo, did not put secrets in the image or command, and removed the container when finished. [Add any lab-specific image or access-control requirements.]

# Commands Covered in the lab

```bash
docker run alpine echo "Hello, container!"
docker run -d --name web -p 8080:80 nginx
docker logs -f --tail 20 web
docker exec -it web bash
docker stop web
docker start web
docker restart web
docker rm web
```
EOF
