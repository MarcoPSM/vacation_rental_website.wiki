<html>

<head></head>

<body>
    <h1 id='sample'>My First Heading</h1>
    <p>My first paragraph.</p>
</body>

</html>
<h1><span>Development Workflow &amp; Deployment</span></h1>

<h2><span>1. Branch Structure</span></h2>
<p><span>The repository uses three branches:</span></p>
Branch | Purpose -- | -- casasdocemar/dev | Development and testing casasdocemar/main | Production deployment main | Main repository branch (not part of the deployment workflow)

<p><strong><span>Deployment is automatic:</span></strong><span> pushing changes to the corresponding branch triggers an automatic deployment to its respective environment.</span></p>
<div>
    <hr>
</div>

<h2><span>2. Development Workflow (DEV)</span></h2>
<p><span>All requested website changes must be implemented in the </span><code><span>casasdocemar/dev</span></code><span> branch.</span></p>
<h3><span>Step 1 — Switch to the development branch</span></h3><pre><code><span>git switch casasdocemar/dev</span></code></pre>
<h3><span>Step 2 — Fetch the latest remote changes</span></h3><pre><code><span>git fetch origin</span></code></pre>
<h3><span>Step 3 — Synchronize the local branch</span></h3>
<p><span>Rebase the local branch on top of the latest remote version:</span></p><pre><code><span>git rebase origin/casasdocemar/dev</span></code></pre>
<h3><span>Step 4 — Implement the requested changes</span></h3>
<p><span>Make the necessary code changes to the website.</span></p>
<h3><span>Step 5 — Stage and commit the changes</span></h3>
<p><span>Stage the modified files:</span></p><pre><code><span>git add -A</span></code></pre>
<p><span>Review the staged changes:</span></p><pre><code><span>git status</span></code></pre>
<p><span>Create a commit:</span></p><pre><code><span>git commit -m "Your commit message"</span></code></pre>
<p><span>Use a descriptive commit message explaining the changes.</span></p>
<h3><span>Step 6 — Push to the remote repository</span></h3><pre><code><span>git push</span></code></pre>
<p><span>This automatically triggers the deployment to the development environment.</span></p>
<h3><span>Step 7 — Validate the staging website</span></h3>
<p><span>Visit:</span></p>
<p><a href="https://casasdocemar-dev.teste.casasdocemar.pt/"><span>https://casasdocemar-dev.teste.casasdocemar.pt/</span></a></p>
<p><span>Validate the changes and review the website with the client.</span></p>
<p><strong><span>Do not deploy to production until the changes have been validated and approved by the client.</span></strong></p>
<div>
    <hr>
</div>

<h2><span>3. Production Deployment</span></h2>
<p><span>Once the development changes have been validated and approved by the client, they can be deployed to production.</span></p>
<p><span>The deployment is performed by squashing all the changes from </span><code><span>casasdocemar/dev</span></code><span> into </span><code><span>casasdocemar/main</span></code><span>.</span></p>
<p><span>This creates a single commit in the production branch containing the validated changes, keeping the production history clean and easier to follow.</span></p>
<h3><span>Step 1 — Switch to the production branch</span></h3><pre><code><span>git switch casasdocemar/main</span></code></pre>
<h3><span>Step 2 — Fetch the latest remote changes</span></h3><pre><code><span>git fetch origin</span></code></pre>
<h3><span>Step 3 — Synchronize the production branch</span></h3>
<p><span>Ensure the local production branch is up to date:</span></p><pre><code><span>git pull --ff-only origin casasdocemar/main</span></code></pre>
<p><span>The </span><code><span>--ff-only</span></code><span> option prevents accidental merge commits.</span></p>
<h3><span>Step 4 — Squash the development changes</span>
</h3>
<p><span>Merge the changes from the development branch into the production branch as a single staged set of changes:</span></p>
<pre><code>
<span>git merge --squash casasdocemar/dev</span>
<br>Tentar com este comando: <br><span>git merge --no-ff casasdocemar/dev </span>
</code></pre>
<p><span>This does not create a merge commit. The changes are staged and ready to be reviewed and committed.</span></p>
<h3><span>Step 5 — Review the changes</span></h3>
<p><span>Before committing, inspect the complete set of staged changes:</span></p><pre><code><span>git diff --cached</span></code></pre>
<p><span>Make sure that:</span></p>
<ul>
    <li>
        <p><span>Only the intended changes are included.</span></p>
    </li>
    <li>
        <p><span>All changes have been validated in the staging environment.</span></p>
    </li>
    <li>
        <p><span>No unwanted or unrelated changes are being deployed.</span></p>
    </li>
</ul>
<h3><span>Step 6 — Create the production commit</span></h3>
<p><span>Create a single commit containing all the validated changes.</span></p>
<p><span>Example:</span></p><pre><code><span>git commit -m "Correct textual inconsistencies"</span></code></pre>
<p><span>Use a descriptive message that summarizes the changes being deployed.</span></p>
<h3><span>Step 7 — Push to production</span></h3><pre><code><span>git push origin casasdocemar/main</span></code></pre>
<p><span>This automatically triggers the production deployment.</span></p>
<h3><span>Step 8 — Validate the production website</span></h3>
<p><span>Visit:</span></p>
<p><a href="https://casasdocemar.pt/"><span>https://casasdocemar.pt/</span></a></p>
<p><span>Check that the deployment was successful and that the website is working as expected.</span></p>
<div>
    <hr>
</div>

<h2><span>4. Important Notes</span></h2>
<ul>
    <li>
        <p><span>Always develop in </span><code><span>casasdocemar/dev</span></code><span>.</span></p>
    </li>
    <li>
        <p><span>Never push unvalidated changes directly to </span><code><span>casasdocemar/main</span></code><span>.</span></p>
    </li>
    <li>
        <p><span>Always obtain client approval before deploying to production.</span></p>
    </li>
    <li>
        <p><span>Always synchronize the local branch with the remote branch before starting work.</span></p>
    </li>
    <li>
        <p><span>Always review the staged changes with </span><code><span>git diff --cached</span></code><span> before creating the production commit.</span></p>
    </li>
    <li>
        <p><span>Production deployments must use </span><code><span>git merge --squash</span></code><span> to keep the production history clean.</span></p>
    </li>
    <li>
        <p><span>Never use </span><code><span>git push --force</span></code><span> as a routine part of this workflow.</span></p>
    </li>
    <li>
        <p><span>If a rebase or merge produces conflicts, resolve them carefully before continuing.</span></p>
    </li>
</ul>
<div>
    <hr>
</div>

<h2><span>5. Deployment Flow</span></h2>
<p><span>Development (</span><code><span>casasdocemar/dev</span></code><span>) → Push → Staging deployment → Client validation and approval → Switch to production (</span><code><span>casasdocemar/main</span></code><span>) → Squash merge → Review → Commit → Push → Production deployment.</span></p>
to the vacation_rental_website wiki!