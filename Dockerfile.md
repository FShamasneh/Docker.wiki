Big means slow. Big means hard to work with. And big means more potential vulnerabilities and possibly a bigger attack surface!
### Commands
- `docker image build` is the command that reads a Dockerfile and containerizes an application. The `-t` flag tags the image, and the `-f` flag lets you specify the name and location of the Dockerfile. With the -f flag, it is possible to use a Dockerfile with an arbitrary name and in an arbitrary location. The build context is where your application files exist, and this can be a directory on your local Docker host or a remote Git repo.
- The `FROM` instruction in a Dockerfile specifies the base image for the new image you will build. It is usually the first instruction in a Dockerfile and a best-practice is to use images from official repos on this line. The `RUN` instruction in a Dockerfile allows you to run commands inside the image. Each `RUN` instruction creates a single new layer.
- The `COPY` instruction in a Dockerfile adds files into the image as a new layer. It is common to use the `COPY`
instruction to copy your application code into an image.
- The `EXPOSE` instruction in a Dockerfile documents the network port that the application uses.
- The `ENTRYPOINT` instruction in a Dockerfile sets the default application to run when the image is started
as a container.
- Other Dockerfile instructions include `LABEL , ENV , ONBUILD , HEALTHCHECK , CMD` and more…

### Notes
- The process of taking an application and configuring it to run as a container is called **containerizing**
- Containers are all about making apps simple to **build, ship, and run**.
- The process of containerizing an app looks like this:
1. Start with your application code and dependencies
2. Create a *Dockerfile* that describes your app, its dependencies, and how to run it
3. Feed the *Dockerfile* into the `docker image build` command
4. Run container from the image
- A *Dockerfile* is the starting point for creating a container image — it describes an application and tells Docker how to build it into an image.
- All *Dockerfiles* start with the **FROM** instruction. This will be the **base layer** of the image, and the rest of the app will be added on top as additional layers. 
- The `docker image build` command parses the *Dockerfile* one-line-at-a-time starting from the top.
- All non-comment lines are Instructions and take the format `INSTRUCTION argument`. Instruction names are not
case sensitive, but it’s normal practice to write them in UPPERCASE. Some instructions create new layers, whereas others just add metadata to the image config file.
- Examples of instructions that create new layers are `FROM , RUN , and COPY`.
- Examples that create metadata include `EXPOSE , WORKDIR , ENV , and ENTRYPOINT`.
- The basic premise is this — if an instruction is adding **content** such as files and programs to the image, it will create a new layer. If it is adding **instructions** on how to build the image and run the application, it will create metadata.