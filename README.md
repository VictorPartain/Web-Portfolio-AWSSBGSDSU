# Web-Portfolio-AWSSBGSDSU
This is an event that we will build a web Portfolio using CICD and aws cloud services to build personal Web Portfolios.


GitHub Setup: Create a public repo named aws-cloud-portfolio, upload index.html and buildspec.yml, and push to main.

S3 Bucket Setup: Open S3 → Create bucket → Name it sdsu-portfolio-<yourname>-2026 → Uncheck Block all public access → Acknowledge warning → Create.

Enable Static Hosting: Go to bucket Properties → Scroll to Static website hosting → Enable → Index document: index.html → Save.

Attach Policy: Go to bucket Permissions → Bucket policy → Paste s3-bucket-policy.json (update bucket name) → Save.

Create Pipeline: Open CodePipeline → Create pipeline → Name: portfolio-cicd → Source: GitHub (via GitHub App) → Connect repo (main branch).

Build Stage: Select AWS CodeBuild → Create project → Managed image: Amazon Linux, Standard runtime, latest image → Use buildspec.yml from repo.

Deploy Stage: Deploy provider: Amazon S3 → Select your bucket → Check Extract file before deploy → Create pipeline.

Verify & Teardown: Open the S3 static website URL. Edit index.html on GitHub, commit, and watch it auto-update. (Free tier covers 1 active pipeline/month; delete the pipeline after demos if creating extras).

