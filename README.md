# ansible-wordpress — LEMP + WordPress provisioning

Ansible automation that takes a bare Ubuntu server to a running WordPress site
(Nginx, MySQL, PHP-FPM), written during my DevOps engineering training
(DataScientest) and cleaned up for reuse.

Two implementations of the same automation live side by side, on purpose:

| Approach | Entry point | When you'd use it |
|---|---|---|
| **Composed playbooks** | [`install_wordpress.yaml`](install_wordpress.yaml) → imports [`mysql.yaml`](mysql.yaml), [`wordpress.yaml`](wordpress.yaml), [`nginx.yaml`](nginx.yaml) | Reading top-to-bottom, learning, one-off installs |
| **Reusable role** | [`roles/wordpress/`](roles/wordpress/) | Dropping WordPress provisioning into a larger play or sharing via Galaxy |

## What it configures

- **MySQL**: database, dedicated user, privileges (`community.mysql` modules)
- **WordPress**: download, unpack to `/var/www/html`, `wp-config.php` rendered from a Jinja2 template with generated salts
- **Nginx + PHP-FPM**: vhost rendered from [`modeles/nginx-vhost.j2`](modeles/nginx-vhost.j2), handlers restart services only on change (idempotency)

## Usage

```bash
# 1. Point the inventory at your server
cp inventory.example.yaml inventory.yaml   # edit host/IP
$EDITOR host_vars/serveurweb1.datascientest.fr.yaml   # IP + SSH key path

# 2. Set your variables (site name, DB credentials)
$EDITOR group_vars/all.yaml   # wp_db_password is CHANGE_ME on purpose

# 3. Run it
ansible-playbook -i inventory.yaml install_wordpress.yaml
```

Idempotent by design: run it twice, the second run reports `changed=0`.

## Notes

- Task names are in French — the training was delivered in French; the code is
  the universal part. 🇫🇷
- No secrets in this repo: passwords are placeholders, inventory ships as an
  `.example`, and SSH keys are never committed.
