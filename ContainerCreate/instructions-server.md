Here’s the updated and detailed guide for using `janus-server.tar`:

---

## Using the `janus-server.tar` Docker Image

### Step 1: Load the `.tar` File

1. **Navigate to the Directory Containing the `.tar` File**:
   Go to the directory where `janus-server.tar` is located. For example:
   ```bash
   cd ~/Desktop/janus-setup
   ```

   Confirm that the `.tar` file exists:
   ```bash
   ls -lh janus-server.tar
   ```

   Output should confirm its presence:
   ```
   -rw-r--r--  1 user group  500M Jan 21 10:00 janus-server.tar
   ```

2. **Load the Image into Docker**:
   Import the Docker image from the `.tar` file:
   ```bash
   docker load -i janus-server.tar
   ```

3. **Verify the Loaded Image**:
   Check that the `janus-server` image is now available:
   ```bash
   docker images
   ```

   You should see:
   ```
   REPOSITORY      TAG       IMAGE ID       CREATED         SIZE
   janus-server    latest    abc12345...    5 minutes ago   500MB
   ```

---

### Step 2: Run the Container

1. **Start the Container**:
   Use the `docker run` command to create and start a new container:
   ```bash
   docker run -d \
       --name janus-server \
       -p 8088:8088 -p 8089:8089 \
       -p 8188:8188 -p 8989:8989 -p 8189:8189 \
       -p 10000-10200:10000-10200/udp \
       janus-server
   ```

   - **Flags Used**:
     - `-d`: Runs the container in detached mode.
     - `--name janus-server`: Names the container for easier management.
     - `-p`: Maps ports between the host and the container.

2. **Verify the Running Container**:
   Check that the container is up and running:
   ```bash
   docker ps
   ```

   Output should show:
   ```
   CONTAINER ID   IMAGE          COMMAND          ...   PORTS
   abc12345       janus-server   "/opt/janus/bin..." ...   0.0.0.0:8088->8088/tcp
   ```

---

### Step 3: Mount Configuration Files (Optional)

If you need to customize `janus.jcfg`, `janus.plugin.streaming.jcfg`, or `janus.plugin.videoroom.jcfg`, mount the configuration files:

1. **Prepare the Files**:
   Create a directory on your host machine (e.g., `~/janus-config`) and place the configuration files in it:
   ```bash
   ~/janus-config/
   ├── janus.jcfg
   ├── janus.plugin.streaming.jcfg
   └── janus.plugin.videoroom.jcfg
   ```

2. **Run the Container with Mounts**:
   Use the `-v` flag to mount the directory containing the configuration files:
   ```bash
   docker run -d \
       --name janus-server \
       -p 8088:8088 -p 8089:8089 \
       -p 8188:8188 -p 8989:8989 -p 8189:8189 \
       -p 10000-10200:10000-10200/udp \
       -v ~/janus-config:/opt/janus/etc/janus \
       janus-server
   ```

   - `~/janus-config`: Path on the host containing the configuration files.
   - `/opt/janus/etc/janus`: Path in the container where Janus expects configuration files.

---

### Step 4: Test the Setup

1. **Access Janus Interfaces**:
   - Open a browser and navigate to:
     - HTTP: `http://localhost:8088`
     - HTTPS: `https://localhost:8089`

2. **Check Container Logs**:
   Monitor the container logs to verify that Janus is running:
   ```bash
   docker logs -f janus-server
   ```

3. **Restart After File Changes**:
   If you modify any configuration files in the mounted directory, restart the container to apply changes:
   ```bash
   docker restart janus-server
   ```

---

### Step 5: Troubleshooting and Inspection

1. **Inspect the Container**:
   Check the container’s details:
   ```bash
   docker inspect janus-server
   ```

2. **Enter the Container Shell**:
   Access the container to verify files or troubleshoot:
   ```bash
   docker exec -it janus-server bash
   ```

3. **Verify Mounted Files**:
   Ensure the mounted files are correctly mapped inside the container:
   ```bash
   ls /opt/janus/etc/janus
   ```

   Output should list:
   ```
   janus.jcfg
   janus.plugin.streaming.jcfg
   janus.plugin.videoroom.jcfg
   ```

---

### Summary of Commands

1. **Load the `.tar` File**:
   ```bash
   docker load -i janus-server.tar
   ```

2. **Run the Container**:
   ```bash
   docker run -d \
       --name janus-server \
       -p 8088:8088 -p 8089:8089 \
       -p 8188:8188 -p 8989:8989 -p 8189:8189 \
       -p 10000-10200:10000-10200/udp \
       janus-server
   ```

3. **Mount Configuration Files**:
   ```bash
   docker run -d \
       --name janus-server \
       -p 8088:8088 -p 8089:8089 \
       -p 8188:8188 -p 8989:8989 -p 8189:8189 \
       -p 10000-10200:10000-10200/udp \
       -v ~/janus-config:/opt/janus/etc/janus \
       janus-server
   ```

4. **Restart After Changes**:
   ```bash
   docker restart janus-server
   ```

5. **View Logs**:
   ```bash
   docker logs -f janus-server
   ```

---

This ensures you can effectively use `janus-server.tar` and manage your container with configuration file mounting and updates. Let me know if you need further assistance!