# DevOps Node.js E2E Demo

Tools covered: **Git, GitHub, Jenkins, SonarQube, Docker, Terraform, AWS (ECR+EKS), Kubernetes, Prometheus, Grafana**.

## Quickstart

1. **Clone repo & open the `app/` folder locally** to run the sample Node.js service:
   ```bash
   cd app && npm install && npm start
   ```
   Visit `http://localhost:3000/health` and `http://localhost:3000/metrics`.

2. **Dockerize locally:**
   ```bash
   docker build -t devops-nodejs-e2e:local app
   docker run -p 8080:3000 devops-nodejs-e2e:local
   ```

3. **Provision AWS with Terraform:**
   ```bash
   cd terraform
   terraform init
   terraform apply -auto-approve
   ```

4. **Configure kubectl for EKS:**
   ```bash
   aws eks update-kubeconfig --region ap-south-1 --name demo-eks
   kubectl get nodes
   ```

5. **Deploy k8s manifests manually (optional):**
   ```bash
   kubectl create ns demo
   IMAGE="<account>.dkr.ecr.ap-south-1.amazonaws.com/devops-nodejs-e2e:latest"
   sed "s|IMAGE_PLACEHOLDER|$IMAGE|" ../k8s/deployment.yaml | kubectl apply -n demo -f -
   kubectl apply -n demo -f ../k8s/service.yaml
   ```

6. **Install Prometheus & Grafana:**
   See `monitoring/README.txt`.

7. **Run SonarQube locally:**
   ```bash
   cd sonarqube
   docker compose up -d
   # Open http://localhost:9000  (default admin/admin then set a new password)
   ```

8. **Set up Jenkins:**
   - Create credentials:
     - `aws-access-key-id`, `aws-secret-access-key`, `aws-account-id`, `aws-region` (or hardcode region in Jenkinsfile).
   - Configure "SonarQube servers" name: `sonarqube-server` and install *SonarQube Scanner*.
   - Add Jenkins agents with Docker & AWS CLI available.
   - Create a Pipeline job pointing to this repo; use included `Jenkinsfile`.

9. **GitHub webhook → Jenkins:**
   - In GitHub repo settings: Webhooks → add Jenkins URL `http(s)://<jenkins>/github-webhook/`.
   - Install Jenkins plugins: Git, GitHub, Pipeline, Docker, AWS CLI, Kubernetes, SonarQube Scanner.

Once a push happens, Jenkins will test, scan, build & push the image to ECR and deploy to EKS. Prometheus scrapes metrics; Grafana shows dashboards.
