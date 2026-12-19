# Spring Boot CI/CD starter

The API exposes `GET /hello` and returns `{"message":"Hello from Spring Boot!"}`.

## Run locally

Install JDK 21 and Maven 3.6.3 or later. From this folder, run:

```sh
mvn clean verify
java -jar target/hello-api.jar
```

Open http://localhost:8080/hello in your browser. Press Ctrl+C in the terminal to stop the server.

## Run the pipeline on GitHub

Create an empty GitHub repository. From this project folder, replace the example URL and run:

```sh
git init -b main
git add .
git commit -m "Add Spring Boot API and CI/CD workflow"
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
git push -u origin main
```

Open the repository's **Actions** tab. Each push or pull request targeting `main`
runs the endpoint test and builds an executable JAR. The JAR appears under
**Artifacts** on the successful workflow run.

To deliver a versioned copy of the tested JAR through GitHub Releases, tag the
commit and push the tag:

```sh
git tag v0.1.0
git push origin v0.1.0
```

The tag triggers a fresh build. If the tests pass, the release job downloads
the JAR from that run and publishes it under **Releases** using GitHub's
built-in workflow token. GitHub Releases stores the JAR for download.
Running the API online requires a hosting destination.

<!-- Trigger CI/CD workflow -->
