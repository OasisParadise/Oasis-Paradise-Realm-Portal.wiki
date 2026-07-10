Let's go with the Full Docker Compose stack (Caddy + Anubis + Node.js App). This ties your security infrastructure directly into the Node.js/Express backend architecture we just mapped out.
To make the UNIX socket setup work seamlessly across isolated Docker containers, they must share a common volume path (/run/anubis) so Caddy can read the socket created by Anubis.
## 🏗️ Complete Docker Compose Architecture
Create a project directory with the following structure:

├── docker-compose.yml
├── Caddyfile
├── anubis.env
└── app/
    ├── Dockerfile
    └── package.json (and your Express app files)

## 1. The docker-compose.yml File
This orchestrates the frontend proxy, the Anubis challenge layer, and your application backend using a dedicated internal network and a shared volume for the UNIX socket.

services:
  caddy:
    image: caddy:2-alpine
    container_name: caddy-frontend
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile
      - caddy_data:/data
      - caddy_config:/config
      - anubis_socket:/run/anubis
    depends_on:
      - anubis
    networks:
      - mma_network

  anubis:
    image: ghcr.io/techaro/anubis:latest
    container_name: anubis-shield
    restart: unless-stopped
    env_file:
      - anubis.env
    volumes:
      - anubis_socket:/run/anubis
    depends_on:
      - mma-app
    networks:
      - mma_network

  mma-app:
    build: ./app
    container_name: mma-backend
    restart: unless-stopped
    environment:
      - PORT=3000
      - NODE_ENV=production
    networks:
      - mma_network
volumes:
  caddy_data:
  caddy_config:
  anubis_socket:
networks:
  mma_network:
    driver: bridge

## 2. The Updated anubis.env
Because the application runs inside its own Docker container rather than on the host machine's localhost, the TARGET environment variable must point to the service name defined in your compose file.

BIND=/run/anubis/default.sock
BIND_NETWORK=unix
SOCKET_MODE=0666

# Points to the mma-app container name inside the Docker network
TARGET=http://mma-backend:3000

DIFFICULTY=4
METRICS_BIND=:9090
COOKIE_DYNAMIC_DOMAIN=true
HS512_SECRET=your-very-long-random-production-secret-key-here

## 3. The Caddyfile
Caddy handles automatic SSL generation and routes public traffic over the shared volume directly into the Anubis UNIX socket.

your-domain.com {
    # Route all traffic through the Anubis protection socket
    reverse_proxy unix//run/anubis/default.sock {
        # Ensure the real visitor IP is forwarded down the line
        header_up X-Real-IP {remote_host}
    }
}

------------------------------
## 🚀 Deployment Checklist

* Update Domain: Replace your-domain.com in the Caddyfile with your actual live domain.
* Generate Secret: Change HS512_SECRET to a cryptographically secure string to prevent cookie tampering.
* Verify Backend Port: Ensure your Node.js application is configured to listen on port 3000 inside its Dockerfile/code.
* Launch Stack: Run docker compose up -d --build to pull the images, compile your app, and launch the secure environment.

Would you like to extend this deployment layout to include Cloudflare authenticated origin pulls to prevent attackers from bypassing Caddy entirely, or should we look at configuring Prometheus metrics via that :9090 port?

