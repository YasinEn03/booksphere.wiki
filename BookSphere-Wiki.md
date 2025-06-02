<html>
<body>
<!--StartFragment--><html><head></head><body><h1>BookSphere Wiki</h1>
<p>Welcome to the <strong>BookSphere</strong> documentation. This wiki provides a structured overview of the project including setup, usage, architecture, testing, deployment, and contribution guidelines.</p>
<hr>
<h2>📖 Overview</h2>
<p>BookSphere is an Angular-based application designed to manage books with features such as create, update, view details, and authentication via Keycloak.</p>
<p>Technologies used:</p>
<ul>
<li>
<p>Angular 19</p>
</li>
<li>
<p>Angular Material</p>
</li>
<li>
<p>Cypress for E2E testing</p>
</li>
<li>
<p>Keycloak for authentication</p>
</li>
<li>
<p>GitHub Actions for CI/CD</p>
</li>
</ul>
<hr>
<h2>🛠️ Installation &amp; Setup</h2>
<h3>Prerequisites</h3>
<ul>
<li>
<p>Node.js (v18 or newer)</p>
</li>
<li>
<p>Angular CLI</p>
</li>
<li>
<p>npm</p>
</li>
<li>
<p>A running Keycloak instance</p>
</li>
</ul>
<h3>Local Setup</h3>
<pre><code class="language-bash">git clone https://github.com/YasinEn03/booksphere.git
cd booksphere
npm ci
</code></pre>
<h3>Start Development Server</h3>
<pre><code class="language-bash">npm start
</code></pre>
<p>Access the app at <code inline="">http://localhost:4200</code></p>
<h3>Environment Configuration</h3>
<p>Environment settings can be found in <code inline="">src/environments/environment.ts</code>. Adjust Keycloak settings as needed.</p>
<hr>
<h2>🔐 Authentication</h2>
<p>BookSphere uses <strong>Keycloak</strong> for secure login.</p>
<p>Configuration:</p>
<ul>
<li>
<p>Adjust the realm, client ID, and URL according to your Keycloak instance</p>
</li>
</ul>
<p>Test Credentials (default):</p>
<ul>
<li>
<p><strong>Username:</strong> <code inline="">admin</code></p>
</li>
<li>
<p><strong>Password:</strong> <code inline="">p</code></p>
</li>
</ul>
<hr>
<h2>🗂️ Project Structure</h2>
<pre><code class="language-plaintext">src/
  app/
    app/          # Components
    pages/
         home/       # Home
         list/       # List all books
         detail/     # Book detail view
         login/      # Loginpage
         redirect/   # redirection like "page not found"
         user/       # user-informations
    rest/            # Files & Pages for Rest
    security/         # Keycloak 
cypress/
  e2e/            # Cypress E2E test specs
</code></pre>
<hr>
<h2>🚦 Routing</h2>

Route | Purpose
-- | --
/login  | Login with Keycloak
/home   | BookSphere main page
/search | Search a specific book
/list   | Get all Books in the database
/adjust | Modify book entries
/create | Create new books
/user   | Display user informations (require login)
/detail/:id | View book details
/access-denied | If user does not have specific "admin"-rights
/**     | Page is not existing


<hr>
<h2>🧪 Testing</h2>
<h3>Unit Tests</h3>
<pre><code class="language-bash">npm test
</code></pre>
<h3>End-to-End (Cypress)</h3>
<pre><code class="language-bash">npm run e2e
</code></pre>
<p>This runs the Angular app and executes Cypress tests headlessly.</p>
<p>To open Cypress GUI:</p>
<pre><code class="language-bash">npm run cypress:open
</code></pre>
<hr>
<h2>⚙️ Continuous Integration (CI)</h2>
<p>Configured via <strong>GitHub Actions</strong> to:</p>
<ul>
<li>
<p>Run on every push/pull request to <code inline="">main</code></p>
</li>
<li>
<p>Build the app</p>
</li>
<li>
<p>Wait for server readiness</p>
</li>
<li>
<p>Run Cypress tests</p>
</li>
</ul>
<p>Workflow defined in <code inline="">.github/workflows/ci.yml</code></p>
<p>Branch protection ensures:</p>
<ul>
<li>
<p>Only the repo owner can push directly to <code inline="">main</code></p>
</li>
<li>
<p>Pull Requests are required for changes</p>
</li>
</ul>
<hr>
<h2>🤝 Contribution Guide</h2>
<ol>
<li>
<p>Fork the repository</p>
</li>
<li>
<p>Create a feature branch</p>
<pre><code class="language-bash">git checkout -b feature/my-feature
</code></pre>
</li>
<li>
<p>Make your changes</p>
</li>
<li>
<p>Commit and push</p>
<pre><code class="language-bash">git commit -m "Add my feature"
git push origin feature/my-feature
</code></pre>
</li>
<li>
<p>Open a Pull Request</p>
</li>
</ol>
<blockquote>
<p>Direct pushes to <code inline="">main</code> are blocked. Always use a PR.</p>
</blockquote>
<hr>
<h2>🧾 License</h2>
<p>This project is licensed.</p>
<hr>
<h2>📬 Contact</h2>
<p>For questions or support, feel free to open an issue on GitHub.</p>
<hr>
<p><em>Thank you for using and contributing to BookSphere!</em></p></body></html><!--EndFragment-->
</body>
</html># BookSphere Wiki

Welcome to the **BookSphere** documentation. This wiki provides a structured overview of the project including setup, usage, architecture, testing, deployment, and contribution guidelines.

---

## 📖 Overview

BookSphere is an Angular-based application designed to manage books with features such as create, update, view details, and authentication via Keycloak.

Technologies used:

* Angular 19
* Angular Material
* Cypress for E2E testing
* Keycloak for authentication
* GitHub Actions for CI/CD

---

## 🛠️ Installation & Setup

### Prerequisites

* Node.js (v18 or newer)
* Angular CLI
* npm
* A running Keycloak instance

### Local Setup

```bash
git clone https://github.com/YasinEn03/booksphere.git
cd booksphere
npm ci
```

### Start Development Server

```bash
npm start
```

Access the app at `http://localhost:4200`

### Environment Configuration

Environment settings can be found in `src/environments/environment.ts`. Adjust Keycloak settings as needed.

---

## 🔐 Authentication

BookSphere uses **Keycloak** for secure login.

Configuration:

* Located in `src/app/keycloak/keycloak.config.ts`
* Adjust the realm, client ID, and URL according to your Keycloak instance

Test Credentials (default):

* **Username:** `admin`
* **Password:** `p`

---

## 🗂️ Project Structure

```plaintext
src/
  app/
    adjust/       # Adjust existing books
    create/       # Create new books
    detail/       # Book detail view
    shared/       # Shared components & services
    auth/         # Keycloak integration
  assets/
  environments/   # Environment configs
cypress/
  e2e/            # Cypress E2E test specs
```

---

## 🚦 Routing

| Route         | Purpose             |
| ------------- | ------------------- |
| `/login`      | Login with Keycloak |
| `/home`       | Book overview       |
| `/adjust`     | Modify book entries |
| `/create`     | Create new books    |
| `/detail/:id` | View book details   |

---

## 🧪 Testing

### Unit Tests

```bash
npm test
```

### End-to-End (Cypress)

```bash
npm run e2e
```

This runs the Angular app and executes Cypress tests headlessly.

To open Cypress GUI:

```bash
npm run cypress:open
```

---

## ⚙️ Continuous Integration (CI)

Configured via **GitHub Actions** to:

* Run on every push/pull request to `main`
* Build the app
* Wait for server readiness
* Run Cypress tests

Workflow defined in `.github/workflows/e2e.yml`

Branch protection ensures:

* Only the repo owner can push directly to `main`
* Pull Requests are required for changes

---

## 🤝 Contribution Guide

1. Fork the repository
2. Create a feature branch

   ```bash
   git checkout -b feature/my-feature
   ```
3. Make your changes
4. Commit and push

   ```bash
   git commit -m "Add my feature"
   git push origin feature/my-feature
   ```
5. Open a Pull Request

> Direct pushes to `main` are blocked. Always use a PR.


---

## 📬 Contact

For questions or support, feel free to open an issue on GitHub.

---

*Thank you for using and contributing to BookSphere!*