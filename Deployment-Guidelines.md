# Part One: docker-related scripts
### 1. Create `Dockerfile`, `.dockerignore`, and `compose.yml` 

- `.dockerignore`

> [!TIP]
> For more help, visit the .dockerignore file reference guide at https://docs.docker.com/engine/reference/builder/#dockerignore-file

```
**/.DS_Store
**/.dockerignore
**/.env
**/.git
**/.gitignore
**/.project
**/.settings
**/.vs
**/.vscode
**/.next
**/.cache
**/*.*proj.user
**/docker-compose*
**/compose.y*
**/Dockerfile*
**/node_modules
**/npm-debug.log
**/secrets.dev.yaml
**/values.dev.yaml
**/build
**/dist
LICENSE
README.md

# Include any files or directories that you don't want to be copied to your
# container here (e.g., local build artifacts, temporary files, etc.).
```

- `Dockerfile` 
  - **Front-end**: `Vite`, see [cohort2-learnhub-vite/Dockerfile](https://github.com/CleverseAcademy/cohort2-learnhub-vite/blob/main/Dockerfile) for a reference
  - **Back-end**: `Express ↔️ Prisma ↔️ PostgreSQL`, see [cohort2-learnhub-api/Dockerfile](https://github.com/CleverseAcademy/cohort2-learnhub-api/blob/8b4f1552f1c23a7ff983aef97534d53f55b9faaa/Dockerfile) for a reference
- `compose.yml` 
  
  Compose file must includes both front-end and back-end, along with all necessary databases.

  See [cd-compose-deployment/showcases/compose.yml](https://github.com/CleverseAcademy/cd-compose-deployment/blob/6290663687d35de64b61a93a03fd99985ce9eec5/showcases/compose.yml) for a reference.
### 2. Test by spin up a compose system to see if things goes as expected 

```sh
docker compose up --build
```

The result should be look like this:
![Expected compose output](images/compose.png)

### 3. Build and push your image to Docker Hub™️

**For sake of simplicity, we'll use shell environment variables extensively from now on.**

**Before continuing, set the DockerHub username and repository prefix as an environment variable with the following command:**
```sh
export DOCKERHUB_USERNAME=<your Docker Hub username>
export PROJECT_NAME=<project name>
```

- **Front-end:** `-web`
  - Build docker image with the following command
    ```sh
    docker build -t $DOCKERHUB_USERNAME/$PROJECT_NAME-web:0.0.1 \
      --build-arg=<necessary build arguments, e.g., VITE_API_HOST.> \
      --build-arg=<build-argument-2-to-n> \
      <./front-end/root/path>
    ```

    i.e.
    ```sh
    docker build -t $DOCKERHUB_USERNAME/$PROJECT_NAME-web:0.0.1 \
      --build-arg=VITE_API_HOST=http://localhost:8080 \
      ./cohort2-learnhub-vite
    ```
  - Push to Docker Hub registry with the following command
    ```sh
    docker push $DOCKERHUB_USERNAME/$PROJECT_NAME-web:0.0.1
    ```
- **Back-end:** `-api`
  
  - Build docker image with following command

    ```sh
    docker build -t $DOCKERHUB_USERNAME/$PROJECT_NAME-api:0.0.1 <./back-end/root/path>
    ```
  - Push to Docker Hub registry with the following command
    ```sh
    docker push $DOCKERHUB_USERNAME/$PROJECT_NAME-api:0.0.1
    ```
> [!IMPORTANT]
> For ARM-powered machine, please contact *Tiger* for multi-platform supports

### 4. Remove `build:` from `compose.yml` and use `image:` instead.

Or use a following template:
```yaml
version: "3.8"
services:
  webpage:
    image: ${DOCKERHUB_USERNAME}/${PROJECT_NAME}-web:0.0.1
    ports:
      - 80:80
  api:
    image: ${DOCKERHUB_USERNAME}/${PROJECT_NAME}-api:0.0.1
    secrets:
      - source: node-env
        target: /app/.env
    ports:
      - 8080:8080
    # `depends_on` tells Docker Compose to start the database before your application.
    depends_on:
      db:
        condition: service_healthy
  db:
    image: postgres:15
    restart: always
    user: postgres
    volumes:
      # The `db-data` volume persists the database data between container restarts.
      - db-data:/var/lib/postgresql/data
    secrets:
      - db-password
    environment:
      - POSTGRES_PASSWORD_FILE=/run/secrets/db-password
    expose:
      - 5432
    ports:
      - 5432:5432
    healthcheck:
      test: ["CMD", "pg_isready"]
      interval: 3s
      timeout: 5s
      retries: 5
volumes:
  # The `db-data` volume persists the database data between container restarts.
  db-data:
secrets:
  # The `db-password` secret is used to set the database password.
  db-password:
    file: secrets/pg-password.txt
  node-env:
    file: secrets/node-env.txt
```

Then run:
```sh
docker compose up
```

The outcome should be the same as a previous run.

# Part Two: cloud server procurement
### 1. Choose your cloud provider

- Google: [Compute Engine](https://cloud.google.com/compute/docs/create-linux-vm-instance)
- Vultr: [Deploy New Server](https://my.vultr.com/deploy/)
- AWS: [Amazon EC2](https://aws.amazon.com/ec2/?did=ft_card&trk=ft_card)

The most preferred cloud provider is *AWS*, as they offer [a free tier](https://aws.amazon.com/free/?all-free-tier.sort-by=item.additionalFields.SortRank&all-free-tier.sort-order=asc&awsf.Free%20Tier%20Types=*all&awsf.Free%20Tier%20Categories=categories%23compute).

For more information, please contact *Tiger*, *Men*, or *A* for further support.

### 2. Setup a new server instance

1. Launch a new instance.
> [!TIP]
> If your cloud provider is AWS, click [here](https://ap-southeast-1.console.aws.amazon.com/ec2/home?region=ap-southeast-1#LaunchInstances:) to create a new instance in *ap-southeast-1* region.

2. If necessary, generate a 4096-bit RSA key pair using command below:
    ```sh
    ssh-keygen -t rsa -b 4096 -C "<your_instance_name>"
    ```
> [!NOTE]
> Typically, you can request key pairs from AWS by navigating to [Network & Security > Key Pairs](https://ap-southeast-1.console.aws.amazon.com/ec2/home?region=ap-southeast-1#KeyPairs:), so you don't need to manage key pairs from your end.

3. Configure firewall policy to **DROP** all incoming traffic by default, and allow only traffic matching following rules:

    | IP version | Protocol | Port | Source | Description | AWS Type |
    | :---: | :---: | --- | --- | --- | --- |
    | IPv4 | TCP | 22 | 0.0.0.0/0 | SSH | SSH |
    | IPv4 | TCP | 3000 | 0.0.0.0/0 | Compose Deployment | Custom TCP |
    | IPv4 | TCP | 80 | 0.0.0.0/0 | Website service (Front-end) | HTTP |
    | IPv4 | TCP | 8080 | 0.0.0.0/0 | API service (Back-end) | Custom TCP |
> [!TIP]
> For AWS, visit [EC2 Security Groups](https://ap-southeast-1.console.aws.amazon.com/ec2/home?region=ap-southeast-1#SecurityGroups:), then navigate to a group matching to your instance.
> 
> Typically the security group's name is `launch-wizard-1`

> [!CAUTION]
> ❗️❗️❗️ ALWAYS ENSURE THAT FIREWALL RULES ARE PROPERLY CONFIGURED BEFORE PROCEEDING TO THE NEXT STEP 
> 
> Otherwise, be prepared to say goodbye to your hard work for the previous two weeks with no meaning at all. And in the future, it will become more serious when your customer information gets leaked.



### 3. SSH to your new server and setup a Docker system

**Before continuing, set the SSH private key path and the instance IP address as an environment variable with the following command:**
```sh
export SSH_PRIVATE_KEY=</path/to/your/private/key/.pem/file>
export INSTANCE_IP=<your.server.I.P>
```

1. Start the ssh-agent in the backgound
    ```sh
    eval "$(ssh-agent -s)"
    ```
2. Add your SSH private key to the `ssh-agent` 
    ```sh
    ssh-add $SSH_PRIVATE_KEY
    ```
3. Use you SSH private key as an identity to connect to your server
    
    For AWS:
    ```sh
    ssh -i $SSH_PRIVATE_KEY admin@$INSTANCE_IP 
    ```

    For Vultr: 
    ```sh
    ssh -i $SSH_PRIVATE_KEY root@$INSTANCE_IP 
    ```

    After successfully ssh into a server, you should get a welcome message with information like the screenshot below.
    ![Expected ssh output](images/ssh-screenshot.png)
4. Setup Docker on the server by follows the official documentation:
   - [Docker installation guideline](https://docs.docker.com/engine/install/) 
   - [Post-installation (recommended)](https://docs.docker.com/engine/install/linux-postinstall/)

# Part Three: system deployment

## At a remote server
### 1. Create a `production` directory, and `cd` into `production`
  ```sh
  mkdir production && cd production
  ```
### 2. Generate a deployment key pair
Generate cryptographic elliptic curve *P-256* key pair for the `deployer` service with the following command:
 1. Generate a private key
    ```sh
    openssl genpkey -algorithm EC -out cd_priv.pem \
    -pkeyopt ec_paramgen_curve:P-256 \
    -pkeyopt ec_param_enc:named_curve
    ```
 2. Export public key from the previous step
    ```sh
    openssl pkey -in cd_priv.pem -pubout -out cd_public.pem
    ```

  Let's take a look with: 

  ```sh
  ls
  ```

  It should be two files placed under a `production` folder like a screenshot below:
  ![production folder structure](images/prod-production-ls.png)

## At a local machine
### 3. Create `.env.prod` file
Copy your `DOCKERHUB_USERNAME`, `PROJECT_NAME` variables into `.env.prod` using the following command:

```sh
echo "DOCKERHUB_USERNAME=$DOCKERHUB_USERNAME" >> .env.prod
echo "PROJECT_NAME=$PROJECT_NAME" >> .env.prod
```

### 4. Add a deployment service to the `compose.yml`
   - Under a `services:` section, add a `deployer` service

      ```yaml
        deployer:
          image: cloudiana/compose-deployment:0.0.5
          ports:
            - 3000:3000
          environment:
            - CD_HOST_COMPOSE_WORKING_DIR=${PRODUCTION_DIR}
          env_file:
            - .env.prod
          volumes:
            - .env.prod:${PRODUCTION_DIR}/.env.prod
            - ./compose.yml:/bin/compose.yml
            - /var/run/docker.sock:/var/run/docker.sock
          secrets:
            - pubkey
      ```
   - Under a `secrets:` section, add a `pubkey` secret

      ```yaml
        pubkey:
          file: cd_public.pem
      ```
    
### 5. Secure copy `compose.yml`, `.env.prod`, and `secrets/*` from local to a remote instance

```sh
scp -i $SSH_PRIVATE_KEY -r compose.yml .env.prod secrets root@$INSTANCE_IP:~/production
```

## Back to remote instance again

### 6. Set `PRODUCTION_DIR` environment variable before start a full-fledged system

set `PRODUCTION_DIR` environment variables in remote instance with the following command:

```sh
echo "PRODUCTION_DIR=$(pwd)" >> .env.prod
```

### 7. (Optional) `prisma db push` setup

For most relational database, e.g. PostgreSQL, it's necessary to setup schema before running our application.

Use the following command to setup the database schema with `prisma db push`

```sh
docker compose run api npx --yes prisma db push
```

The result should be look like screenshot below:

![Alt text](images/prod-db-push.png)

### 8. Then start the compose system with an `--env-file` flag 
```sh
docker compose --env-file=.env.prod up
```

The result should be look like this:
![production expected compose result](images/prod-compose-expected.png)

## Let's get back to the local machine
### 9. Test your deployment from a local browser

Let's browse your website to see if things work as expected.

| Service | Binding | Protocol + Hostname | Example |
| --- | :---: | --- | --- |
| **Front-End:** `webpage` | `TCP/80` | http://`server_ip` | http://45.76.181.219/
| **Back-End:** `api` | `TCP/8080` | http://`server_ip`:8080 | http://45.76.181.219:8080/

### 10. Test if deployment service is running properly

1. Setup deployment private key locally by run the following command:
    ```sh
    export CD_CLI_PRIVATE_KEY_PEM=$(ssh -i $SSH_PRIVATE_KEY root@$INSTANCE_IP "cat ~/production/cd_priv.pem")
    ```
2. Use `@cloud-bombard/deployment-cli@0.0.10` to test connectivity between the deployment service and client by run the following command:
    ```sh
    npx @cloud-bombard/deployment-cli@0.0.10 next-deployment --target=$INSTANCE_IP webpage
    ```

    The result should be look like this
    ![cloud bombard next-deployment result](images/next-deployment-1.png)


### 11. (Optional) Deploy a new image to an existing service from local

Let's say we found that `cloudiana/learnhub-web:0.0.1` is not properly configured for remote host API. so we need to build a new image again.

We could use the same build command from [Part One: Step 3](#3-build-and-push-your-image-to-docker-hub%EF%B8%8F)

```sh
docker build -t $DOCKERHUB_USERNAME/$PROJECT_NAME-web:0.0.2-rc0 \
  --build-arg=VITE_API_HOST=http://45.76.181.219:8080 \
  ./cohort2-learnhub-vite
```

```sh
docker push $DOCKERHUB_USERNAME/$PROJECT_NAME-web:0.0.2-rc0
```

After built and pushed a new image to Docker Hub repository successfully, we can deploy a new image from our local machine with the following command:

```sh
npx @cloud-bombard/deployment-cli@0.0.10 deploy \
  --target=$INSTANCE_IP --priority=0 \
  --image=$DOCKERHUB_USERNAME/$PROJECT_NAME-web:0.0.2-rc0 \
  webpage
```

And check a next deployment being executed after roughly 4 minutes with:
```sh
npx @cloud-bombard/deployment-cli@0.0.10 next-deployment --target=$INSTANCE_IP webpage
```

The result of two `npx @cloud-bombard/deployment-cli@0.0.10` runs above should look like a screenshot below:

![cloud bombard result](images/deploy-1.png)

# Part Four: GitHub Workflow setup

## Organization secrets
| Name | Description | Where to get | Example |
| --- | --- | --- | --- |
| `DOCKERHUB_TOKEN` | Docker Hub Personal Access Token | https://hub.docker.com/settings/security | dckr_pat_6DiLWimTRM57LdlfmGBhvV8PZic |
| `CD_HOST` | Server Instance IP Address | Cloud provider, e.g. AWS. | 45.67.171.129 |
| `CD_CLI_PRIVATE_KEY_PEM` | Deployment private key generated from [Part Three: Step 2](#2-generate-a-deployment-key-pair) | `ssh -i $SSH_PRIVATE_KEY root@$INSTANCE_IP "cat ~/production/cd_priv.pem" \| pbcopy` | -----BEGIN PRIVATE KEY----- <br /> MIGHAgEAMBMGByqGSM49AgEGCCqGSM49AwEHBG0wawIBAQQgUnA8SBK/BNEmE0TY <br />6pg6apfDM3U431LRie2jlTmeR5KhRANCAAROW8YJ1dCptu5is8kIBQQqp0W3Vvm0<br />UsqttpI0cBmmiYU9uXhepn25olgKkSQi1+UmFX66FTtv7YSZStuF+1+p<br />-----END PRIVATE KEY----- |


## Organization variables

| Name | Description | Where to get | Example |
| --- | --- | --- | --- |
| `DOCKERHUB_USERNAME` | Docker Hub username | https://hub.docker.com/u/`DOCKERHUB_USERNAME` | cloudiana |


## Repository variables

| Name | Description | Where to get | Example |
| --- | --- | --- | --- |
| `CD_SERVICE` | Deployment service name | under `services:` section, i.e. [showcases/compose.yml#L10](https://github.com/CleverseAcademy/cd-compose-deployment/blob/6290663687d35de64b61a93a03fd99985ce9eec5/showcases/compose.yml#L10). | api |
| `IMAGE_NAME` | Docker image output name | `echo $PROJECT_NAME-$CD_SERVICE` | learnhub-api |

And copy GitHub Workflows below to your `.github/workflows` directory

```yaml
name: Image build and deploy to server
on:
  push:
    branches: [main]
jobs:
  build-docker-image:
    runs-on: ubuntu-latest
    outputs:
      image: ${{ fromJson(steps.build.outputs.metadata)['image.name'] }}
    steps:
      - name: checkout
        uses: actions/checkout@v4
      - name: Login to Docker Hub
        uses: docker/login-action@v3
        with:
          username: ${{ vars.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}
      - run: |
          echo "SHORTENED_SHA=${GITHUB_SHA:0:7}" >> $GITHUB_OUTPUT &&
          echo "REF_TAG=$(sed -e "s/\//\./g" <<< $REF_NAME)" >> $GITHUB_OUTPUT
        id: params
        env:
          GITHUB_SHA: ${{ github.sha }}
          REF_NAME: ${{ github.ref_name }}
      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3
      - name: Build and push
        id: build
        uses: docker/build-push-action@v5
        with:
          context: .
          push: true
          tags: ${{ vars.DOCKERHUB_USERNAME }}/${{ vars.IMAGE_NAME }}:${{ steps.params.outputs.REF_TAG }}-${{steps.params.outputs.SHORTENED_SHA}}

  request-deployment:
    needs: [build-docker-image]
    uses: CleverseAcademy/cd-compose-deployment/.github/workflows/deploy.yaml@main
    with:
      image: ${{ needs.build-docker-image.outputs.image }}
      service_name: ${{ vars.CD_SERVICE }}
    secrets:
      host: ${{ secrets.CD_HOST }}
      private_key: ${{ secrets.CD_CLI_PRIVATE_KEY_PEM }}
```

