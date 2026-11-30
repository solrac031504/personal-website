# Personal Website

The source for [carlosarturogonzalezzavaleta.com](https://carlosarturogonzalezzavaleta.com), Carlos Arturo Gonzalez Zavaleta's personal portfolio website.

The site presents an introduction, contact links, experience, education, projects, and a portrait. It also shows a birthday portrait on the configured birthday.

## Repository layout

- `personal-website/` - Next.js application
- `deploy/` - systemd, Nginx, and server update configuration
- `.github/workflows/ci.yaml` - pull request build and lint checks
- `.github/workflows/deploy.yaml` - deploys to the production VM over SSH

## Technology

- Next.js 16
- React 19
- TypeScript
- Tailwind CSS 4
- ESLint 9

## Local development

Use Node.js 25 and npm.

```bash
cd personal-website
npm ci
```

Create `.env.local` in `personal-website/`:

```dotenv
NEXT_PUBLIC_BIRTHDAY="MM/DD/YYYY"
```

Start the development server:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Validation

Run the same checks used by CI:

```bash
cd personal-website
npm run lint
npm run build
```

You can also run the TypeScript checker:

```bash
npm run type-check
```

## Production deployment

The production host uses Nginx as a reverse proxy in front of Next.js on `127.0.0.1:3000`. The Nginx and systemd configuration are in `deploy/`.

The rate-limit zone in `deploy/personal-website.nginx-limits.conf` must be installed as `/etc/nginx/conf.d/personal-website-limits.conf`. Ensure `/etc/nginx/nginx.conf` includes `/etc/nginx/conf.d/*.conf` inside its `http` block, where `limit_req_zone` is valid. The site configuration in `deploy/personal-website.nginx.conf` uses that named zone, so install the snippet before enabling the site configuration. From the repository root, install it with:

```bash
sudo install -m 0644 deploy/personal-website.nginx-limits.conf /etc/nginx/conf.d/personal-website-limits.conf
sudo nginx -t && sudo systemctl reload nginx
```

On the server, `deploy/update.sh`:

1. Pulls the latest code for the currently checked-out branch.
2. Checks for `personal-website/.env.production`.
3. Installs dependencies with `npm ci`.
4. Builds the application.
5. Restarts the `personal-website` systemd service.
6. Verifies that the service is active.

The application must have `.env.production` with a `NEXT_PUBLIC_BIRTHDAY` value before deployment.

The GitHub Actions workflow deploys on pushes to `main` and can also be started manually. The deploy job uses the GitHub `production` environment; configure these secrets in that environment:

- `VM_HOST` - the VM hostname or IP address.
- `VM_USER` - the SSH account that can run the update script (typically `deploy`).
- `VM_SSH_PRIVATE_KEY` - an unencrypted private key dedicated to GitHub Actions; paste the complete key (including its begin/end lines) into the secret. The workflow accepts normal multiline keys and escaped `\n` line breaks; add the matching public key to that account's `authorized_keys`.
- `VM_SSH_KNOWN_HOSTS` - the VM's SSH host-key entry, collected and fingerprint-verified out of band.

Optionally set `VM_SSH_PORT` as a variable in the `production` environment when SSH does not use port 22 (it defaults to 22). The VM must have the repository checked out at `/srv/personal-website/app` on `main`, GitHub access for `git pull`, and the server prerequisites described above. The workflow does not use a self-hosted runner; it connects to the VM and runs `deploy/update.sh` there.
