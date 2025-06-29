<html>
<body>
<!--StartFragment--><html><head></head><body><p><strong>Home</strong><br>
Welcome to the <strong>Ansible Scaffold</strong> project! This wiki contains all the documentation you need to provision, configure, and deploy infrastructure using our modular, production-grade Ansible playbooks.</p>
<p><strong>Pages</strong></p>
<ul>
<li>
<p><a href="https://chatgpt.com/c/Installation-&amp;-Setup">Installation &amp; Setup</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/Roles-&amp;-Functions">Roles &amp; Functions</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/Inventory-&amp;-Variables">Inventory &amp; Variables</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/CI-CD-Integration">CI/CD Integration</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/Contributing">Contributing</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/FAQ">FAQ</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/Changelog">Changelog</a></p>
</li>
</ul>
<hr>
<h2>Installation &amp; Setup</h2>
<p><strong>Prerequisites</strong></p>
<ul>
<li>
<p>Control Node: Ansible ≥ 2.13, Python&nbsp;3.x</p>
</li>
<li>
<p>ansible-lint</p>
</li>
<li>
<p>CLI tools (if used): packer, vault, argocd, opa, fluentd</p>
</li>
</ul>
<p><strong>Steps</strong></p>
<ol>
<li>
<p><strong>Clone the repo</strong></p>
<pre><code class="language-bash">git clone git@github.com:mikeholownych/infra-agent-net-ansible.git
cd infra-agent-net-ansible
</code></pre>
</li>
<li>
<p><strong>Install dependencies</strong></p>
<pre><code class="language-bash">pip install ansible ansible-lint
</code></pre>
</li>
<li>
<p><strong>Configure vault password</strong></p>
<ul>
<li>
<p>Edit or replace <code inline="">.vault_pass.txt</code> with your vault secret</p>
</li>
</ul>
</li>
<li>
<p><strong>Populate global variables</strong></p>
<ul>
<li>
<p>Open <code inline="">group_vars/all.yml</code> and set <code inline="">site_name</code>, and any other globals</p>
</li>
</ul>
</li>
<li>
<p><strong>Set role defaults</strong></p>
<ul>
<li>
<p>Edit <code inline="">roles/&lt;role&gt;/defaults/main.yml</code> for each role</p>
</li>
</ul>
</li>
</ol>
<hr>
<h2>Roles &amp; Functions</h2>

Role | Purpose | Default Variables
-- | -- | --
provisioning | Create VMs and LXC containers on Proxmox | pve_host, pve_user, pve_password
immutable_infrastructure | Build VM/container images with Packer | packer_version, etc.
gitops | Deploy applications via ArgoCD | argocd_server, git_repo_url
blue_green | Perform blue/green traffic switching | target_color
secrets_management | Integrate with Vault | vault_addr, vault_token
testing_matrix | Run configuration and integration tests | role_name
ci_quality_gates | Enforce ansible-lint, Trivy, OPA policies | trivy_version, opa_version
multi_site | Configure multi-site networking | site_name
self_service_portal | Deploy ArgoCD-based self-service web portal | portal_api_url, portal_repo_url
docs_site | Build and serve documentation (e.g., MkDocs) | mkdocs_version
audit | Stream logs with Fluentd and integrate with SIEM; enforce OPA audit rules | siem_host, siem_port, opa_version
orchestrator | Launch orchestration app via Docker Compose v2 | /srv/orchestrator
backups | Schedule cron jobs for DB dumps and ZFS snapshots | db_host, backup_dir
rbac | Manage application RBAC via API | rbac_api_url, rbac_username


<hr>
<h2>Inventory &amp; Variables</h2>
<ul>
<li>
<p><strong>Static inventory</strong>: <code inline="">inventory/production.yml</code></p>
</li>
<li>
<p><strong>Global</strong>: <code inline="">group_vars/all.yml</code></p>
</li>
<li>
<p><strong>Role defaults</strong>: <code inline="">roles/&lt;role&gt;/defaults/main.yml</code></p>
</li>
<li>
<p><strong>Using Vault</strong>: vault-encrypt any sensitive entries and reference <code inline="">.vault_pass.txt</code></p>
</li>
</ul>
<hr>
<h2>CI/CD Integration</h2>
<p>We use <strong>GitHub Actions</strong> to lint and syntax-check on every push to <code inline="">main</code>:</p>
<pre><code class="language-yaml"># .github/workflows/ansible-lint.yml
jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Setup Python &amp; Ansible
        run: |
          pip install ansible ansible-lint
      - name: Create vault password stub
        run: echo "changeme" &gt; .vault_pass.txt
      - name: Run ansible-lint
        run: ansible-lint . --exclude .vault_pass.txt
      - name: Syntax check
        run: |
          ansible-playbook --vault-password-file .vault_pass.txt \
            --syntax-check -i inventory/production.yml playbook.yml
</code></pre>
<hr>
<h2>Contributing</h2>
<ol>
<li>
<p>Fork the repo</p>
</li>
<li>
<p>Create a feature branch</p>
</li>
<li>
<p>Commit with lint passing and tests green</p>
</li>
<li>
<p>Open a pull request against <code inline="">main</code></p>
</li>
</ol>
<hr>
<h2>FAQ</h2>
<p><strong>Q:</strong> How do I add a new site?<br>
<strong>A:</strong></p>
<ul>
<li>
<p>Add a new <code inline="">inventory/&lt;site&gt;.yml</code></p>
</li>
<li>
<p>Set <code inline="">site_name: &lt;site&gt;</code> in your <code inline="">group_vars/all.yml</code> or a site-specific vars file</p>
</li>
</ul>
<p><strong>Q:</strong> Where do I store secrets?<br>
<strong>A:</strong></p>
<ul>
<li>
<p>Encrypt with <code inline="">ansible-vault encrypt_string</code> or use <code inline="">vault_password_file</code> for group_vars</p>
</li>
</ul>
<hr>
<h2>Changelog</h2>
<ul>
<li>
<p><strong>v1.0.0</strong>: Initial release with full role scaffold</p>
</li>
<li>
<p><strong>v1.1.0</strong>: Migrate to Docker Compose v2 plugin</p>
</li>
<li>
<p><strong>v1.1.1</strong>: Fix inline cron mapping and hostvars interpolation</p>
</li>
</ul></body></html><!--EndFragment-->
</body>
</html>**Home**
Welcome to the **Ansible Scaffold** project! This wiki contains all the documentation you need to provision, configure, and deploy infrastructure using our modular, production-grade Ansible playbooks.

**Pages**

* [[Installation & Setup](https://chatgpt.com/c/Installation-&-Setup)](Installation-&-Setup)
* [[Roles & Functions](https://chatgpt.com/c/Roles-&-Functions)](Roles-&-Functions)
* [[Inventory & Variables](https://chatgpt.com/c/Inventory-&-Variables)](Inventory-&-Variables)
* [[CI/CD Integration](https://chatgpt.com/c/CI-CD-Integration)](CI-CD-Integration)
* [[Contributing](https://chatgpt.com/c/Contributing)](Contributing)
* [[FAQ](https://chatgpt.com/c/FAQ)](FAQ)
* [[Changelog](https://chatgpt.com/c/Changelog)](Changelog)

---

## Installation & Setup

**Prerequisites**

* Control Node: Ansible ≥ 2.13, Python 3.x
* ansible-lint
* CLI tools (if used): packer, vault, argocd, opa, fluentd

**Steps**

1. **Clone the repo**

   ```bash
   git clone git@github.com:mikeholownych/infra-agent-net-ansible.git
   cd infra-agent-net-ansible
   ```
2. **Install dependencies**

   ```bash
   pip install ansible ansible-lint
   ```
3. **Configure vault password**

   * Edit or replace `.vault_pass.txt` with your vault secret
4. **Populate global variables**

   * Open `group_vars/all.yml` and set `site_name`, and any other globals
5. **Set role defaults**

   * Edit `roles/<role>/defaults/main.yml` for each role

---

## Roles & Functions

| Role                      | Purpose                                                                   | Default Variables                       |
| ------------------------- | ------------------------------------------------------------------------- | --------------------------------------- |
| provisioning              | Create VMs and LXC containers on Proxmox                                  | `pve_host`, `pve_user`, `pve_password`  |
| immutable\_infrastructure | Build VM/container images with Packer                                     | `packer_version`, etc.                  |
| gitops                    | Deploy applications via ArgoCD                                            | `argocd_server`, `git_repo_url`         |
| blue\_green               | Perform blue/green traffic switching                                      | `target_color`                          |
| secrets\_management       | Integrate with Vault                                                      | `vault_addr`, `vault_token`             |
| testing\_matrix           | Run configuration and integration tests                                   | `role_name`                             |
| ci\_quality\_gates        | Enforce ansible-lint, Trivy, OPA policies                                 | `trivy_version`, `opa_version`          |
| multi\_site               | Configure multi-site networking                                           | `site_name`                             |
| self\_service\_portal     | Deploy ArgoCD-based self-service web portal                               | `portal_api_url`, `portal_repo_url`     |
| docs\_site                | Build and serve documentation (e.g., MkDocs)                              | `mkdocs_version`                        |
| audit                     | Stream logs with Fluentd and integrate with SIEM; enforce OPA audit rules | `siem_host`, `siem_port`, `opa_version` |
| orchestrator              | Launch orchestration app via Docker Compose v2                            | `/srv/orchestrator`                     |
| backups                   | Schedule cron jobs for DB dumps and ZFS snapshots                         | `db_host`, `backup_dir`                 |
| rbac                      | Manage application RBAC via API                                           | `rbac_api_url`, `rbac_username`         |

---

## Inventory & Variables

* **Static inventory**: `inventory/production.yml`
* **Global**: `group_vars/all.yml`
* **Role defaults**: `roles/<role>/defaults/main.yml`
* **Using Vault**: vault-encrypt any sensitive entries and reference `.vault_pass.txt`

---

## CI/CD Integration

We use **GitHub Actions** to lint and syntax-check on every push to `main`:

```yaml
# .github/workflows/ansible-lint.yml
jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Setup Python & Ansible
        run: |
          pip install ansible ansible-lint
      - name: Create vault password stub
        run: echo "changeme" > .vault_pass.txt
      - name: Run ansible-lint
        run: ansible-lint . --exclude .vault_pass.txt
      - name: Syntax check
        run: |
          ansible-playbook --vault-password-file .vault_pass.txt \
            --syntax-check -i inventory/production.yml playbook.yml
```

---

## Contributing

1. Fork the repo
2. Create a feature branch
3. Commit with lint passing and tests green
4. Open a pull request against `main`

---

## FAQ

**Q:** How do I add a new site?
**A:**

* Add a new `inventory/<site>.yml`
* Set `site_name: <site>` in your `group_vars/all.yml` or a site-specific vars file

**Q:** Where do I store secrets?
**A:**

* Encrypt with `ansible-vault encrypt_string` or use `vault_password_file` for group\_vars

---

## Changelog

* **v1.0.0**: Initial release with full role scaffold
* **v1.1.0**: Migrate to Docker Compose v2 plugin
* **v1.1.1**: Fix inline cron mapping and hostvars interpolation