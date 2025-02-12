# **Unoapi Cloud and Chatwoot Uno Express Installation**
![Unoapi_logo](https://github.com/user-attachments/assets/05cbe5ab-c638-4613-a817-c9d9ce3f4b34)

## **Introduction**
This guide covers the installation and initial setup of Unoapi Cloud and Chatwoot Uno. It is recommended to have basic knowledge in the following areas:
- Portainer
- Communication API
- Docker
- Linux Debian or Ubuntu
- Domains

## Server Setup

### Requirements
- It is recommended to use the latest versions of **Debian** or **Ubuntu**.
- The initial setup can be automated with a script that installs the necessary dependencies.

### Automatic Installation
Run the following commands as **root** or with **sudo**:
```bash
wget https://raw.githubusercontent.com/rodrigo-gmengue/unoapi-cloud/refs/heads/tutorials/examples/scripts/serverSetup.sh
sudo sh serverSetup.sh
```
The script will prompt for the Docker network name (default: `network`).
![image](https://github.com/user-attachments/assets/75fd3c69-4b00-443c-b3fd-d8a8bed21141)

### Docker Verification
After installation, check if Docker is running:
```bash
docker ps -a
service docker status
```
![image](https://github.com/user-attachments/assets/04cc55f9-2675-46b3-a79c-f0017b15f08d)

## Automatic Stack Creation

### Variable Configuration
To define the stack variables, run:
```bash
wget https://github.com/rodrigo-gmengue/unoapi-cloud/blob/tutorials/examples/scripts/envSetup.sh
sudo sh envSetup.sh
```

Answer the prompted questions. Only **email, domain, and Docker network** are required. Note: The Docker network name must be the same used in the initial setup or the name of your created Docker network!

![image](https://github.com/user-attachments/assets/91db1427-c279-4aec-90c9-9dca8a0aeb0a)

The generated files will be:
- `docker-compose.yaml`
- `apps-compose.yaml`

### Docker Compose Initialization
```bash
docker compose up -d
```
Wait for the images to load. Once stabilized, access **Portainer** using the domain defined in the `.env` file.

To view the `.env` values, use:
```bash
cat .env
```
Example of an initial `.env` file:
![image](https://github.com/user-attachments/assets/cd0e2fa2-31ac-4eb5-9bb0-d05f77c8aa97)

Access Portainer and:
1. Copy the content of `apps-compose.yaml`.
2. Paste it into the `apps` stack inside Portainer.
3. Start the stack.

![image](https://github.com/user-attachments/assets/20516ae2-af81-4662-a46e-689a39d43db2)

## Minio Configuration

Access Minio at the defined domain and configure:
- **Menu > Configuration > Region** → Set a value (e.g., `br`).
- **Menu > Buckets** → Create 2 buckets (`unoapi` and `chatwoot`).
- **Edit the created buckets** → Set access policy to **public**.
- **Menu > Access Keys > Create Access Key** → Generate and save `Access Key` and `Secret Key`.
![image](https://github.com/user-attachments/assets/09f618bf-a9ba-4c9b-a6ec-8e5557f8bffd)
![image](https://github.com/user-attachments/assets/731d9cc9-dbab-408d-8aca-db2fd7f89c04)

## Final Configuration Steps

Re-run the `envSetup.sh` script:
```bash
sh envSetup.sh
```
Select **Option 1** and provide:
- Minio region
- Bucket names (`unoapi` and `chatwoot`)
- Access keys

### Unoapi and Chatwoot Stack Creation
Confirm the Unoapi version and select **Option 3** to create the Chatwoot stack.
![image](https://github.com/user-attachments/assets/7824ad8e-3eaf-4461-849c-a8dfe5f59cd8)

The generated files will be:
- `docker-chatwoot.yaml`
- `docker-unoapi.yaml`

Copy the contents of these files and create **two new stacks** in Portainer.

## Initial Chatwoot Configuration
1. Access **Chatwoot** using the configured domain.
2. Navigate to **Super Admin**:
   - **Accounts > Edit Created Account** → Check "API WhatsApp" and save.
   - **Settings > Unoapi** → Configure with `UNOAPI_AUTH_TOKEN` (retrieve it with `cat .env`).
![image](https://github.com/user-attachments/assets/46f020db-0258-4b68-a07f-28de172b956e)
![image](https://github.com/user-attachments/assets/19bc487d-dae9-42b4-9f66-57a23c325d8d)

3. In the Chatwoot panel:
   - **Add Inbox > WhatsApp > Unoapi** → Fill in the required fields.
   - **Next Step > Select Agents**.
   - **More Settings > Unoapi Config Tab** → Save.
   - Generate the QR Code for authentication.
![image](https://github.com/user-attachments/assets/24762a7b-cf2a-4581-8201-aafa09e3d4a4)

## Conclusion
Unoapi Cloud and Chatwoot Uno are now configured and connected!

