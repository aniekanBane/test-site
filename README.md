# Jenkins Starter

A beginner-friendly guide for deploying this static HTML/CSS site with Jenkins and Apache. It uses Docker containers, a shared named volume, and a Jenkins freestyle job.

## What is covered

- Run Jenkins persistently in Docker
- Run Apache HTTP Server for the deployed site
- Share the deployment directory between both containers
- Build and deploy a GitHub repository with a Jenkins freestyle job
- Trigger builds automatically when changes are pushed

## Architecture

```text
GitHub repository
       |
       | SCM polling
       v
Jenkins container ----------+
                           | writes to the shared volume
                           v
                  website_data volume
                           |
                           | mounted by Apache
                           v
                     Apache container
                           |
                           v
                 http://localhost:8081/
```

## Prerequisites

Make sure the following are available:

- Docker or Podman
- Git
- A GitHub account
- A repository containing this site's files

The examples use Docker commands. For Podman, replace `docker` with `podman` where applicable.

## 1. Prepare the site repository

From the project directory, initialize the repository and push it to GitHub:

```shell
git init -b main
git add .
git commit -m "Initial Jenkins starter site"
git remote add origin https://github.com/<username>/<repository>.git
git push -u origin main
```

The repository should include `index.html`, `contact.html`, `styles.css`, and the `static/` directory.

> **Private repositories:** Jenkins needs GitHub credentials. In Jenkins, add a username and personal access token under **Manage Jenkins > Credentials**, then select those credentials in the Git SCM configuration.

## 2. Start Jenkins

Create a persistent Jenkins volume and start the container:

```shell
docker volume create jenkins_home
docker run -d \
  --name jenkins \
  -p 8080:8080 \
  -p 50000:50000 \
  -v jenkins_home:/var/jenkins_home \
  jenkins/jenkins:slim-jdk25
```

Open <http://localhost:8080> and follow the initial setup wizard.

Retrieve the initial administrator password with:

```shell
docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```

During setup:

1. Enter the generated password.
2. Choose **Install suggested plugins**, or install plugins manually.
3. Create your Jenkins administrator account.
4. Confirm `http://localhost:8080` as the Jenkins URL.

The Git plugin is required for this lab.

## 3. Start Apache

Create the shared deployment volume and start Apache:

```shell
docker volume create website_data
docker run -d \
  --name apache-web \
  -p 8081:80 \
  -v website_data:/usr/local/apache2/htdocs/test-site \
  httpd:alpine
```

Apache is initially mounted at <http://localhost:8081/>. The directory may be empty until the Jenkins build runs.

If port `8081` is already in use, choose another host port, for example `-p 8082:80`, and use that port in the verification URL.

## 4. Share the deployment volume with Jenkins

The Jenkins container must be recreated to mount `website_data` at `/var/www/test-site`.

Stop and remove the current Jenkins container:

```shell
docker stop jenkins
docker rm jenkins
```

Start Jenkins again with both persistent volumes:

```shell
docker run -d \
  --name jenkins \
  -p 8080:8080 \
  -p 50000:50000 \
  -v jenkins_home:/var/jenkins_home \
  -v website_data:/var/www/test-site \
  jenkins/jenkins:slim-jdk25
```

Verify that Jenkins can access the deployment directory and has ownership of it:

```shell
docker exec jenkins ls -la /var/www
docker exec jenkins ls -ln /var/www/test-site
```

If the directory has not been created or permissions need repair:

```shell
docker exec -u 0 jenkins mkdir -p /var/www/test-site
docker exec -u 0 jenkins chown -R jenkins:jenkins /var/www/test-site
```

## 5. Create the Jenkins freestyle job

1. From the Jenkins dashboard, select **New Item**.
2. Enter `test-site` as the item name.
3. Select **Freestyle project** and click **OK**.

### Source code management

Under **Source Code Management**, select **Git** and enter:

- **Repository URL:** `https://github.com/<username>/<repository>.git`
- **Credentials:** select credentials for a private repository; leave blank for a public repository
- **Branch Specifier:** `*/main`

![Source code management configuration](/static/imgs/source-code-management.png)
_Figure 1: Git repository configuration in Jenkins._

### Build triggers

Enable **Poll SCM** and use the following schedule to check for changes every two minutes:

```cron
H/2 * * * *
```

Jenkins SCM polling reads a change from GitHub but is not a push trigger. Webhooks provide more immediate builds; polling is sufficient for this lab.

![Build trigger configuration](/static/imgs/build-triggers-setup.png)
_Figure 2: Poll SCM schedule configuration._

### Build step

Add an **Execute shell** build step and enter:

```shell
cp -R "$WORKSPACE"/. /var/www/test-site/
```

This copies the current workspace, including `index.html`, `contact.html`, `styles.css`, and `static/`.

![Build step configuration](/static/imgs/build-steps-copy-command.png)
_Figure 3: Shell command that deploys the site._

Save the job, then select **Build Now**.

## 6. Verify the deployment

After the first build succeeds, open:

<http://localhost:8081/>

A successful job should show a green status in Jenkins.

![Successful Jenkins build](/static/imgs/successful-trigger.png)
_Figure 4: Jenkins dashboard after a successful build._

To test automatic deployment:

1. Change the site locally.
2. Commit the change.
3. Push it to the `main` branch.
4. Wait for the next polling interval (up to two minutes).
5. Refresh <http://localhost:8081/test-site/>.

## Useful commands

```shell
# View container status
docker ps

# View Jenkins logs
docker logs jenkins

# View Apache logs
docker logs apache-web

# Inspect the deployed files
docker exec jenkins ls -la /var/www/test-site

# Restart Jenkins
docker restart jenkins

# Restart Apache
docker restart apache-web
```

## Troubleshooting

### Jenkins cannot find the Git plugin or repository

- Confirm the Git plugin is installed under **Manage Jenkins > Plugins**.
- Confirm the repository URL and branch name.
- For private repositories, verify that the selected credentials use a valid GitHub personal access token.

### The deployed page does not load

- Confirm the build completed successfully in the Jenkins job.
- Check the shared files with `docker exec jenkins ls -la /var/www/test-site`.
- Confirm Apache is running with `docker ps`.
- Open <http://localhost:8081> exactly`.

### Jenkins reports a permission denied error

Reset ownership inside the container:

```shell
docker exec -u 0 jenkins chown -R jenkins:jenkins /var/www/test-site
```

### Port 8080 or 8081 is already in use

Stop the process using the port or change the Docker host port:

```shell
docker run -d --name jenkins -p 8082:8080 ...
docker run -d --name apache-web -p 8083:80 ...
```

The ellipsis above represents the remaining volume arguments from the start commands.

## Cleanup

Remove the containers and named volumes when the done:

```shell
docker rm -f jenkins apache-web
docker volume rm jenkins_home website_data
```
