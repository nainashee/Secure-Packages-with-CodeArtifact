<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Secure Packages with CodeArtifact

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-devops-codeartifact-updated)

**Author:** Hussain Ashfaque  
**Email:** nain.ashee@gmail.com

---

![Image](http://learn.nextwork.org/confident_teal_noble_watermelon/uploads/aws-devops-codeartifact-updated_1d79e699)

---

## Introducing Today's Project!

In this project, I will demonstrate how to set up AWS CodeArtifact, create a repository for a project, and configure IAM permissions to allow a web application to access the repository. The project will verify that the WebApp successfully connects to CodeArtifact. This exercise aims to deepen my understanding of secure artifact management, dependency sharing, and integration of AWS services within a CI/CD workflow.

### Key tools and concepts

The key AWS services I used were CodeArtifact, IAM, and EC2. Through this project, I learned how to set up and manage artifact repositories, configure IAM roles and policies for secure access, and use EC2 instances to build and deploy applications. I also gained hands-on experience with Maven configuration, authentication tokens, and package publishing in CodeArtifact. Overall, this project helped me understand how AWS services integrate to support secure software build and dependency management workflows.

### Project reflection

This project took me approximately two to three hours to complete. The most challenging part was configuring Maven and CodeArtifact authentication, especially dealing with permission and token errors. It was most rewarding to see everything come together — successfully connecting my EC2 instance, IAM role, and CodeArtifact repository, and finally being able to publish and validate my own package. It gave me a much deeper understanding of how AWS services integrate in real-world DevOps workflows.

This project is part three of a series of DevOps projects where I'm building a CI/CD pipeline! I'll be working on the next project tomorrow.

---

## CodeArtifact Repository

AWS CodeArtifact is a secure, centralized repository for storing all your software packages and dependencies. When developers build applications, they often rely on dozens (or even hundreds) of third-party libraries and internal packages.

An artifact repository provides a consistent and reliable place to store, manage, and retrieve these components. This ensures that every build uses trusted, version-controlled dependencies rather than random downloads from the internet.

Engineering teams use artifact repositories like CodeArtifact because they deliver three major benefits:

Security – Control who can access which packages, and ensure all dependencies come from trusted sources.

Reliability – Prevent build failures by using a stable, centralized source for all packages.

Control – Manage versions, approvals, and package lifecycles in one place, keeping your development process organized and predictable

A domain in CodeArtifact is like a container that holds multiple repositories within an organization. It helps centralize management by allowing shared settings, access controls, and permissions across all repositories. This makes it easier to manage dependencies and maintain consistency across different projects.

A CodeArtifact repository can have an upstream repository, which lets it pull packages from another source when they aren’t already available locally.

My repository’s upstream repository is Maven Central, allowing CodeArtifact to automatically fetch and cache public Java dependencies for faster, more reliable builds.

![Image](http://learn.nextwork.org/confident_teal_noble_watermelon/uploads/aws-devops-codeartifact-updated_n4o5p6q7)

---

## CodeArtifact Security

### Issue

To access CodeArtifact, we need provide IAm permiion to our Ec2 intace to access CodeArtifact I ran into an error when retrieving a token because I have not provided the IAM permision yet.

### Resolution

To resolve the permissions error, I created an IAM policy that grants my EC2 instance access to AWS CodeArtifact. I then attached that policy to a new IAM role and assigned the role to my EC2 instance. This fixed the issue because the instance can now securely connect to CodeArtifact using the permissions defined in the IAM role, without relying on manual security tokens.

It’s a security best practice to use IAM roles because they provide temporary, automatically rotated credentials instead of hardcoding access keys. This reduces the risk of credential leaks, accidental exposure, or misuse. IAM roles also enforce the principle of least privilege, ensuring that instances or services only get the permissions they truly need.

---

## The JSON policy attached to my role

The JSON policy I set up grants my EC2 instance permission to authenticate and interact with AWS CodeArtifact.

It allows actions such as:

GetAuthorizationToken – to generate a temporary token for authentication.

GetRepositoryEndpoint – to retrieve the endpoint URL of the CodeArtifact repository.

ReadFromRepository – to download packages and dependencies.

GetServiceBearerToken (from STS) – to exchange credentials for CodeArtifact access.

These permissions are necessary so that my EC2 instance (and Maven) can securely connect to CodeArtifact, authenticate, and pull required packages during the build process.

![Image](http://learn.nextwork.org/confident_teal_noble_watermelon/uploads/aws-devops-codeartifact-updated_23rp7q8r9)

---

## Maven and CodeArtifact

### To test the connection between Maven and CodeArtifact, I compiled my web app using settings.xml

The settings.xml file configures Maven to connect securely to AWS CodeArtifact by specifying the repository URL, authentication token, and credentials. It defines the server settings and repository details so that Maven knows where to fetch dependencies and where to publish artifacts. In short, it acts as the bridge between Maven and CodeArtifact, enabling authenticated package retrieval during builds.

Compiling means converting source code written by humans into a format that a computer can understand and execute. In other words, it translates high-level programming language (like Java or C++) into machine code or bytecode that the computer’s processor can run.

![Image](http://learn.nextwork.org/confident_teal_noble_watermelon/uploads/aws-devops-codeartifact-updated_c17eace8)

---

## Verify Connection

After compiling, I checked the nextwork-devops-cicd repository. I didn’t see any new packages in it, which means the build process pulled dependencies from the repository but didn’t publish any new artifacts back to CodeArtifact.

![Image](http://learn.nextwork.org/confident_teal_noble_watermelon/uploads/aws-devops-codeartifact-updated_1d79e699)

---

## Uploading My Own Packages

In a project extension, I decided to create a custom Java utility package that contains shared logic and helper methods used across multiple applications in my organization. This is useful in situations where different teams need to reuse the same code securely without publishing it publicly. Hosting it in AWS CodeArtifact allows us to keep it private, version-controlled, and easily accessible only to authorized AWS users or CI/CD pipelines.

To create my own package, I first generated a simple test file called secret-mission.txt, then compressed it into an archive using:

tar -czvf secret-mission.tar.gz secret-mission.txt


This created a .tar.gz package file that I could upload or store in CodeArtifact.

Next, I generated a SHA-256 security hash for the package using:

sha256sum secret-mission.tar.gz


I exported the hash value into an environment variable (ASSET_SHA256) to verify the file’s integrity later.

This ensures that if the package is ever altered or corrupted, I can detect it immediately by comparing the hash value.

To publish the package, I uploaded my custom .tar.gz file to my CodeArtifact repository. When I look at the package details in CodeArtifact, I can see the package name, version, format (generic), domain, and repository it belongs to. It also shows metadata such as the SHA-256 checksum, size, and upload timestamp, confirming the package was stored successfully.

This view helps verify that my package was uploaded correctly and that its integrity matches the hash I generated earlier.

To validate my packages, I compared the SHA-256 hash I generated locally with the one CodeArtifact returned after publishing. I also checked the package details in the CodeArtifact console to confirm the package name, version, and status showed as “Published.” Seeing the same hash value and published status confirmed the package uploaded successfully and its integrity was maintained.

![Image](http://learn.nextwork.org/confident_teal_noble_watermelon/uploads/aws-devops-codeartifact-updated_sm12-upload)

---

---
