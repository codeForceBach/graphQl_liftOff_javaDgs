# Lift-off I: Basics — Java Edition
## Lesson 1: Feature overview and setup

*Converted from the official [Apollo Odyssey Lift-off Part 1](https://www.apollographql.com/tutorials/lift-off-part1/01-feature-overview-and-setup) tutorial (TypeScript) to a Java backend stack: **Netflix DGS Framework** + **Spring Boot** + **Gradle**. The React frontend is unchanged, since Java has no frontend equivalent — only the `server/` app is rewritten.*

---

## 👋 Welcome

We're building the same full-stack app as the original course: **Catstronauts**, a learning platform for adventurous cats who want to explore the universe 😺🚀.

The first feature: fetch a (mocked) list of learning tracks from a GraphQL API and display them in a card grid on the homepage.

We'll use the same **schema-first design** approach as the original:

1. **Defining the schema** — identify the data the client needs, and structure the schema around it.
2. **Backend implementation** — build the GraphQL API. In the original this is Apollo Server; here it's **DGS (Domain Graph Service) Framework** running on Spring Boot. We'll use mocked data for now.
3. **Frontend implementation** — unchanged: a React client consuming the API.

Schema-first design still gives us the same benefit here: frontend and backend teams can work in parallel once the schema (`.graphqls` file) is agreed on.

---

## Ignition sequence...

### Prerequisites

Instead of Node.js on the backend, our stack is:

- **Java 17+** (DGS/Spring Boot 4.x requires Java 17 minimum)
- **Gradle** (we'll use the Gradle wrapper, so a local Gradle install isn't required)
- **Spring Boot 4.x**
- **Netflix DGS Framework** for GraphQL

The frontend keeps its original prerequisite: **Node.js** for React.

You should be comfortable with basic Java syntax, Spring annotations (`@Component`, `@Service`, etc. — DGS adds its own like `@DgsComponent`), and the same React/JSX concepts as the original (`import`, `map`, JSX, React Hooks).

Check your Java version:

```shell
java -version
```

You want `17` or higher. If you don't have Java installed, grab a JDK from [Adoptium](https://adoptium.net/) or use a version manager like `sdkman`.

### Project structure

We'll build a full-stack app composed of two parts, same layout as the original course:

- The backend app in the `server/` directory — now a **Gradle-based Spring Boot + DGS** project instead of a Node/Express project
- The frontend app in the `client/` directory — unchanged React app

```
📦 catstronauts-java

 ┣ 📂 client                          (unchanged React app — same as original repo)
 ┃ ┣ 📂 public
 ┃ ┣ 📂 src
 ┃ ┣ 📄 index.html
 ┃ ┣ 📄 package.json
 ┃ ┗ 📄 vite.config.js

 ┣ 📂 server                          (Java/DGS instead of Node/Apollo Server)
 ┃ ┣ 📂 src
 ┃ ┃ ┣ 📂 main
 ┃ ┃ ┃ ┣ 📂 java/com/liftOff_JavaDgs/server
 ┃ ┃ ┃ ┃ ┣ 📄 ServerApplication.java
 ┃ ┃ ┃ ┃ ┣ 📂 datafetchers
 ┃ ┃ ┃ ┃ ┗ 📂 types
 ┃ ┃ ┃ ┗ 📂 resources
 ┃ ┃ ┃ ┃ ┣ 📄 application.yml
 ┃ ┃ ┃ ┃ ┗ 📂 schema
 ┃ ┃ ┃ ┃ ┃ ┗ 📄 schema.graphqls
 ┃ ┣ 📄 build.gradle
 ┃ ┣ 📄 settings.gradle
 ┃ ┗ 📄 gradlew / gradlew.bat

 ┣ 📂 final                           (final state of the project, added as we go)
 ┃ ┣ 📂 client
 ┃ ┗ 📂 server

 ┗ 📄 README.md
```

Open the project in your favorite IDE — **IntelliJ IDEA** is the natural choice for the Java side (it has first-class Gradle and Spring Boot support), but VS Code with the Java extension pack works too.

---

### Let's start with the server app

Since we're not cloning the original Node starter repo for the backend, we'll scaffold a fresh Spring Boot + DGS project instead. The easiest way is [Spring Initializr](https://start.spring.io/):

**Spring Initializr settings:**
- Project: **Gradle - Groovy** (or Kotlin DSL if you prefer)
- Language: **Java**
- Spring Boot: latest stable 4.x
- Group: `com.catstronauts`
- Artifact: `server`
- Java: **17** (or 21)
- Dependencies: **Spring Web**

Then add the DGS starter dependency by hand — Initializr doesn't list it. Open `server/build.gradle` and make it look like this:

```groovy
plugins {
    id 'java'
    id 'org.springframework.boot' version '4.0.7'
    id 'io.spring.dependency-management' version '1.1.7'
}

group = 'com.liftOff_JavaDgs'
version = '0.0.1-SNAPSHOT'

java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(17)
    }
}

repositories {
    mavenCentral()
}

ext {
    set('netflixDgsVersion', "11.1.0")
}

dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-webservices'
    implementation 'com.netflix.graphql.dgs:graphql-dgs-spring-graphql-starter'

    testImplementation 'org.springframework.boot:spring-boot-starter-webservices-test'
    testImplementation 'com.netflix.graphql.dgs:graphql-dgs-spring-graphql-starter-test'
    testRuntimeOnly 'org.junit.platform:junit-platform-launcher'
}

dependencyManagement {
    imports {
        mavenBom "com.netflix.graphql.dgs:graphql-dgs-platform-dependencies:${netflixDgsVersion}"
    }
}

tasks.named('test') {
    useJUnitPlatform()
}
```

> ⚠️ **DGS version note:** DGS 11.x is the correct pairing for Spring Boot 4.x and is actively maintained. DGS 12+ (also Spring Boot 4) defaults to Jackson 3 — stick with 11.x for now to avoid that migration complexity.

Task!

I've created the Gradle/Spring Boot/DGS project skeleton.

### Run the server app

In a terminal, navigate to the `server/` directory and run:

```shell
.\gradlew bootRun
```

On Windows:

```powershell
gradlew.bat bootRun
```

There's nothing to see yet — we haven't defined a schema or any data fetchers, so DGS has nothing to serve. That's exactly the same "nothing here yet" state the original tutorial leaves you in after `npm start`. We'll fix that in the next lessons.

By default, DGS (via Spring Boot) starts on **port 8080**, and exposes the GraphQL endpoint at:

```
http://localhost:8080/graphql
```

(Compare to Apollo Server's default of `http://localhost:4000/`.)

Task!

I've installed server dependencies and confirmed the app starts.

---

### Next, the client app

The frontend is unchanged from the original tutorial — it's plain React/Vite and doesn't care whether the backend is written in Node or Java, since it only talks to it over HTTP via GraphQL.

Clone just the client portion from the original starter repo (or copy the `client/` folder out of it):

```shell
git clone https://github.com/apollographql/odyssey-lift-off-part1
```

Then, in a terminal, navigate to the repo's `client/` directory and run:

On MacOS/Linux

```shell
npm install && npm start
```

On Windows

```powershell
npm install; npm start
```

The console should show a link to the running app at `http://127.0.0.1:3000/` (or `localhost:3000`). Not much will render yet — same as the original tutorial at this stage.

Task!

I've installed client packages and the app runs.

---

### Watch out! Did something go wrong?

#### **Check your Java version**

Run `java -version`. DGS on Spring Boot 3.x needs Java 17+.

#### **Gradle wrapper permission denied (macOS/Linux)**

If `./gradlew bootRun` fails with a permissions error, make the wrapper executable:

```shell
chmod +x gradlew
```

#### **Port 8080 already in use**

If something else is already running on port 8080, set a different port in `server/src/main/resources/application.yml`:

```yaml
server:
  port: 4000
```

#### **Error: getaddrinfo ENOTFOUND localhost (frontend)**

Same as the original tutorial — this is a Vite/React issue, unrelated to the backend language. Fix it in `client/vite.config.js`:

```js
server: {
  host: '127.0.0.1',
  port: 3000
},
```

---

**We're all set. Let's start building our full-stack Catstronauts app — Java edition!**

Next: *Feature data requirements* — where we'll figure out exactly what data our schema needs to expose (unchanged conceptually from the original), then start defining that schema for DGS in the lesson after.
