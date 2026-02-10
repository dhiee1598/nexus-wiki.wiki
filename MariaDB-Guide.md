# Linux Workspace + Homelab Server Setup Guide

Storage and Docker configuration guide for a combined workspace and homelab server.

## System Specifications
- **CPU:** AMD Ryzen 7 5700G (8 cores/16 threads)
- **RAM:** 16GB
- **Storage:**
  - 2x 128GB SSD (one for OS, one for Docker)
  - 2x 500GB HDD (combined for bulk storage)

## Prerequisites
- Linux distribution already installed on first SSD
- Basic system packages installed and updated
- User account with sudo privileges

---

## Part 1: Configure Storage

### 1.1 Identify Your Drives

```bash
# List all drives
lsblk

# Example output:
# NAME        SIZE TYPE
# sda         500G disk  ← HDD 1
# sdb         500G disk  ← HDD 2
# nvme0n1     128G disk  ← SSD 1 (OS installed)
# └─nvme0n1p1  127G part (mounted as /)
# nvme1n1     128G disk  ← SSD 2 (for Docker)
```

**Note your actual device names - they may differ!**

### 1.2 Setup LVM for HDDs (1TB Combined Storage)

```bash
# Install LVM tools
sudo pacman -S lvm2

# Create physical volumes (REPLACE sda/sdb with your actual HDD names)
sudo pvcreate /dev/sda /dev/sdb

# Create volume group named "storage"
sudo vgcreate storage /dev/sda /dev/sdb

# Create logical volume using all available space
sudo lvcreate -l 100%FREE -n data storage

# Format as ext4
sudo mkfs.ext4 /dev/storage/data

# Create mount point
sudo mkdir /mnt/storage

# Mount the volume
sudo mount /dev/storage/data /mnt/storage

# Make it mount automatically on boot
echo '/dev/storage/data /mnt/storage ext4 defaults 0 2' | sudo tee -a /etc/fstab

# Set ownership to your user
sudo chown -R $USER:$USER /mnt/storage

# Verify it's mounted
df -h | grep storage
```

### 1.3 Setup Second SSD for Docker

```bash
# Identify your second SSD (the one NOT used for OS)
lsblk

# Format it (REPLACE nvme1n1 with your actual device name)
sudo mkfs.ext4 /dev/nvme1n1

# Create mount point
sudo mkdir /mnt/docker

# Get the UUID of the drive
sudo blkid /dev/nvme1n1

# Copy the UUID from output (looks like: UUID="xxxx-xxxx-xxxx")

# Add to fstab for auto-mount (REPLACE UUID_HERE with your actual UUID)
echo 'UUID=UUID_HERE /mnt/docker ext4 defaults 0 2' | sudo tee -a /etc/fstab

# Mount the drive
sudo mount -a

# Set ownership to your user
sudo chown -R $USER:$USER /mnt/docker

# Verify it's mounted
df -h | grep docker
```

---

## Part 2: Install and Configure Docker

### 2.1 Install Docker

```bash
# Install Docker and Docker Compose
sudo pacman -S docker docker-compose

# Add your user to docker group (so you don't need sudo)
sudo usermod -aG docker $USER

# Enable Docker to start on boot
sudo systemctl enable docker
sudo systemctl start docker
```

### 2.2 Move Docker to Second SSD

```bash
# Stop Docker service
sudo systemctl stop docker

# Create Docker directory structure on second SSD
sudo mkdir -p /mnt/docker/docker

# Copy existing Docker data to new location
sudo rsync -aP /var/lib/docker/ /mnt/docker/docker/

# Configure Docker to use new location
sudo nano /etc/docker/daemon.json
```

**Add this content to the file:**
```json
{
  "data-root": "/mnt/docker/docker"
}
```

**Save and exit:** Press `Ctrl+O`, `Enter`, then `Ctrl+X`

```bash
# Start Docker with new configuration
sudo systemctl start docker

# Verify Docker is using the new location
docker info | grep "Docker Root Dir"
# Should show: Docker Root Dir: /mnt/docker/docker

# Test Docker installation
docker run hello-world

# Log out and log back in for group changes to take effect
exit
# Then log back in
```

---

## Part 3: Create Organized Directory Structure

### 3.1 Docker Directory Structure

```bash
# Create organized Docker directories
mkdir -p /mnt/docker/compose
mkdir -p /mnt/docker/appdata
mkdir -p /mnt/docker/logs

# Set proper permissions
sudo chown -R $USER:$USER /mnt/docker
```

**Directory purposes:**
- `/mnt/docker/docker/` - Docker engine data (images, containers, volumes)
- `/mnt/docker/compose/` - Docker Compose YAML files
- `/mnt/docker/appdata/` - Application data and configs
- `/mnt/docker/logs/` - Application logs

### 3.2 Storage Directory Structure

```bash
# Create organized storage directories
mkdir -p /mnt/storage/media/{movies,tv,music,photos}
mkdir -p /mnt/storage/downloads/{complete,incomplete}
mkdir -p /mnt/storage/backups
mkdir -p /mnt/storage/documents
mkdir -p /mnt/storage/shared

# Set proper permissions
sudo chown -R $USER:$USER /mnt/storage
```

### 3.3 Workspace Directory (on OS SSD)

```bash
# Create workspace directory in home folder
mkdir -p ~/workspace/{projects,scripts,temp}
```

---

## Part 4: Directory Structure Summary

```
/home/your-user/
└── workspace/              ← Work files (on OS SSD - 128GB)
    ├── projects/
    ├── scripts/
    └── temp/

/mnt/docker/               ← Docker storage (on second SSD - 128GB)
├── docker/                ← Docker engine data
├── compose/               ← Docker Compose files
├── appdata/               ← Container persistent data
│   ├── portainer/
│   ├── plex/
│   └── [other apps]/
└── logs/                  ← Application logs

/mnt/storage/              ← Bulk storage (LVM on 2x500GB HDDs = 1TB)
├── media/
│   ├── movies/
│   ├── tv/
│   ├── music/
│   └── photos/
├── downloads/
│   ├── complete/
│   └── incomplete/
├── backups/
├── documents/
└── shared/
```

---

## Part 5: Install Portainer (Docker Management UI)

### 5.1 Create Portainer Compose File

```bash
# Create compose file
nano /mnt/docker/compose/portainer-compose.yml
```

**Add this content:**
```yaml
version: '3.8'

services:
  portainer:
    image: portainer/portainer-ce:latest
    container_name: portainer
    restart: unless-stopped
    ports:
      - "9000:9000"
      - "9443:9443"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - /mnt/docker/appdata/portainer:/data
    networks:
      - portainer_network

networks:
  portainer_network:
    driver: bridge
```

**Save and exit:** `Ctrl+O`, `Enter`, `Ctrl+X`

### 5.2 Deploy Portainer

```bash
# Navigate to compose directory
cd /mnt/docker/compose

# Start Portainer
docker-compose -f portainer-compose.yml up -d

# Check if it's running
docker ps
```

### 5.3 Access Portainer

1. Open browser and go to: `http://localhost:9000`
2. Create admin account on first visit
3. Select "Get Started" to manage local Docker environment

---

## Part 6: Example Docker Compose Template

### 6.1 General Template Structure

Create this template for future services:

```bash
nano /mnt/docker/compose/template-compose.yml
```

```yaml
version: '3.8'

services:
  app-name:
    image: image/name:tag
    container_name: app-name
    restart: unless-stopped
    ports:
      - "host-port:container-port"
    volumes:
      - /mnt/docker/appdata/app-name:/config
      - /mnt/storage/media:/media
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Asia/Manila
    networks:
      - app_network

networks:
  app_network:
    driver: bridge
```

### 6.2 Get Your PUID and PGID

```bash
# Find your user ID and group ID
id $USER

# Output example:
# uid=1000(username) gid=1000(username)
# Use these numbers in your compose files
```

---

## Part 7: System Monitoring Commands

### Useful Commands

```bash
# Check disk usage
df -h

# Check LVM status
sudo lvs
sudo vgs
sudo pvs

# Check Docker disk usage
docker system df

# View running containers
docker ps

# View all containers (including stopped)
docker ps -a

# View Docker logs
docker logs container-name

# View system resources
htop  # (install with: sudo pacman -S htop)
```

---

## Part 8: Backup Strategy

### 8.1 Important Directories to Backup

- `/mnt/docker/compose/` - Your compose files
- `/mnt/docker/appdata/` - Application configurations
- `~/workspace/` - Your work files

### 8.2 Simple Backup Script

```bash
# Create backup script
nano ~/backup.sh
```

```bash
#!/bin/bash
BACKUP_DIR="/mnt/storage/backups"
DATE=$(date +%Y%m%d)

# Create backup directory
mkdir -p "$BACKUP_DIR/$DATE"

# Backup Docker compose files
cp -r /mnt/docker/compose "$BACKUP_DIR/$DATE/"

# Backup workspace
cp -r ~/workspace "$BACKUP_DIR/$DATE/"

# Backup important appdata (add your specific apps)
cp -r /mnt/docker/appdata/portainer "$BACKUP_DIR/$DATE/"

echo "Backup completed: $BACKUP_DIR/$DATE"
```

```bash
# Make it executable
chmod +x ~/backup.sh

# Run backup
~/backup.sh
```

---

## Part 9: Common Docker Commands

```bash
# Start containers from compose file
docker-compose -f /mnt/docker/compose/filename.yml up -d

# Stop containers
docker-compose -f /mnt/docker/compose/filename.yml down

# View logs
docker-compose -f /mnt/docker/compose/filename.yml logs -f

# Restart a container
docker restart container-name

# Remove unused images/containers/volumes
docker system prune -a

# Update a container
cd /mnt/docker/compose
docker-compose pull
docker-compose up -d
```

---

## Part 10: Recommended Homelab Services

Popular services you can deploy with Docker Compose:

### Media Management
- **Plex/Jellyfin** - Media server
- **Sonarr** - TV show management
- **Radarr** - Movie management
- **Transmission/qBittorrent** - Download client

### Productivity
- **Nextcloud** - File sync and sharing
- **Vaultwarden** - Password manager
- **Paperless-ngx** - Document management

### Monitoring
- **Uptime Kuma** - Service monitoring
- **Grafana** - Metrics visualization
- **Prometheus** - Metrics collection

### Networking
- **Pi-hole** - Network-wide ad blocking
- **Nginx Proxy Manager** - Reverse proxy
- **WireGuard** - VPN server

---

## Part 11: Troubleshooting

### Docker Issues

**Container won't start:**
```bash
docker logs container-name
```

**Permission denied errors:**
```bash
sudo chown -R $USER:$USER /mnt/docker/appdata/app-name
```

**Port already in use:**
```bash
sudo lsof -i :port-number
# Kill the process or change port in compose file
```

### Storage Issues

**Check LVM status:**
```bash
sudo vgdisplay
sudo lvdisplay
```

**Drive not mounting:**
```bash
# Check fstab
cat /etc/fstab

# Try manual mount
sudo mount -a

# Check for errors
dmesg | tail
```

---

## Part 12: Security Recommendations

1. **Keep system updated:**
   ```bash
   sudo pacman -Syu
   ```

2. **Configure firewall:**
   ```bash
   # Install and enable firewalld
   sudo pacman -S firewalld
   sudo systemctl enable firewalld
   sudo systemctl start firewalld
   
   # Allow SSH and Portainer
   sudo firewall-cmd --permanent --add-service=ssh
   sudo firewall-cmd --permanent --add-port=9000/tcp
   sudo firewall-cmd --reload
   
   # Or use UFW if you prefer
   sudo pacman -S ufw
   sudo ufw enable
   sudo ufw allow ssh
   sudo ufw allow 9000
   ```

3. **Use strong passwords** for all services

4. **Regular backups** - Run backup script weekly

5. **Don't expose services directly to internet** without proper security (VPN, reverse proxy with auth)

---

## Quick Reference

### System Layout
- **OS + Workspace:** First SSD (128GB)
- **Docker:** Second SSD (128GB)
- **Bulk Storage:** 2x HDD via LVM (1TB total)

### Key Directories
- Workspace: `~/workspace/`
- Docker Compose: `/mnt/docker/compose/`
- App Data: `/mnt/docker/appdata/`
- Media/Storage: `/mnt/storage/`

### Management Tools
- Portainer: `http://localhost:9000`
- Docker CLI: Standard docker/docker-compose commands

---

## Next Steps

1. ✅ Complete this setup guide
2. 📦 Deploy your first services via Portainer or Docker Compose
3. 🔧 Configure services according to your needs
4. 💾 Set up regular backups
5. 📊 Consider adding monitoring tools
6. 🔒 Harden security (firewall, VPN, etc.)

---

## Support Resources

- Docker Documentation: https://docs.docker.com
- Docker Compose Reference: https://docs.docker.com/compose
- LVM Documentation: https://www.sourceware.org/lvm2/
- r/selfhosted (Reddit): Community for homelab enthusiasts
- r/homelab (Reddit): Hardware and setup discussions
- r/archlinux (Reddit): Arch Linux community support

---

**Setup Complete! You now have a fully functional workspace + homelab server.**

For questions or issues, refer to the troubleshooting section or relevant documentation links above.