## Jenkins Pipeline for CI/CD using Jenkins + Docker



 ### Step 1: Install Jenkins
- Option 1: Use a local machine (install via .deb, .rpm, or Docker)
- Option 2: Use EC2 (Ubuntu) and install Jenkins
- After install: Access Jenkins on http://localhost:8080 or http://<EC2-IP>:8080
![](./img/Screenshot%202025-11-14%20215630.png)

---

### Step 2: Install Required Plugins
In Jenkins Dashboard:
- Go to Manage Jenkins > Manage Plugins
- Install:
  - Pipeline
  - Git
  - Docker Pipeline
  - Blue Ocean (optional UI)
  ![](./img/plugging.png)


---

### Step 3: Create a GitHub Repo (or Local Repo)
- Add your app code (simple HTML or Node.js app)
- Create a file named *Jenkinsfile* in the root
![](./img/github.png)
---

### Step 4: Sample Jenkinsfile (Declarative Pipeline)
![](./img/vs%20code.png)
----
### Step 5: Set Up Jenkins Job

1. Go to Jenkins Dashboard → New Item
2. Choose Pipeline
3. Connect your GitHub repo:
   - Set up Git credentials if needed
   - Add GitHub Webhook for auto-trigger (in GitHub: Settings > Webhooks)
![](./img/wedhook.png)
---

### Step 6: Trigger Pipeline
- Push changes to your repo
- Jenkins will auto-trigger and run build → test → deploy
- Watch results in the Jenkins console output
![](./img/stage%20view.png)

---

### Done! You now have a simple CI/CD pipeline using Jenkins and Docker.

## KRINJAL V. MATEKAR!!



