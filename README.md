# Pi-hole Docker Compose Setup

A Docker Compose configuration for running dual Pi-hole instances - one for eth0 (main network) and one for eth1 (VLAN network).

## Quick Start

1. **Update Configuration**: Edit `docker-compose.yml` and change:
   - `WEBPASSWORD`: Set your admin password
   - `ServerIP`: Set your server's IP address for each network
   - `TZ`: Set your timezone

2. **Start Pi-hole instances**:
   ```bash
   docker-compose up -d
   ```

3. **Access Admin Panels**:
   - **Pi-hole 1 (eth0)**: `http://your-server-ip:8080/admin`
   - **Pi-hole 2 (eth1)**: `http://your-server-ip:9080/admin`
   - Password: The value you set for `WEBPASSWORD`

## Configuration

### Environment Variables
- `WEBPASSWORD`: Admin interface password
- `DNS1`, `DNS2`: Upstream DNS servers
- `ServerIP`: Your server's IP address for each network
- `TZ`: Timezone
- `VIRTUAL_HOST`: Virtual hostname

### Ports

#### Pi-hole 1 (eth0 network)
- `8053`: DNS (TCP/UDP)
- `8080`: HTTP
- `8443`: HTTPS

#### Pi-hole 2 (eth1 network)
- `9053`: DNS (TCP/UDP)
- `9080`: HTTP
- `9443`: HTTPS

### Volumes
- `./etc-pihole-1`: Pi-hole 1 configuration
- `./etc-dnsmasq.d-1`: DNS configuration for Pi-hole 1
- `./etc-pihole-2`: Pi-hole 2 configuration
- `./etc-dnsmasq.d-2`: DNS configuration for Pi-hole 2

## Network Configuration

### Dual Interface Setup
This setup runs two Pi-hole instances:
- **Pi-hole 1**: Serves the eth0 network (typically 192.168.50.x)
- **Pi-hole 2**: Serves the eth1 network (typically 192.168.20.x)

### Host Routing Required
To route DNS queries to the correct Pi-hole based on source interface, you'll need to configure iptables or nftables rules on the host:

```bash
# Route DNS queries from eth0 to Pi-hole 1 (port 8053)
iptables -t nat -A PREROUTING -i eth0 -p udp --dport 53 -j REDIRECT --to-port 8053
iptables -t nat -A PREROUTING -i eth0 -p tcp --dport 53 -j REDIRECT --to-port 8053

# Route DNS queries from eth1 to Pi-hole 2 (port 9053)
iptables -t nat -A PREROUTING -i eth1 -p udp --dport 53 -j REDIRECT --to-port 9053
iptables -t nat -A PREROUTING -i eth1 -p tcp --dport 53 -j REDIRECT --to-port 9053
```

## Usage

- **Start**: `docker-compose up -d`
- **Stop**: `docker-compose down`
- **Logs**: 
  - `docker-compose logs -f pihole-1` (eth0 network)
  - `docker-compose logs -f pihole-2` (eth1 network)
- **Update**: `docker-compose pull && docker-compose up -d`

## Testing

You can test each Pi-hole instance individually:
- **Pi-hole 1**: `dig @localhost -p 8053 google.com`
- **Pi-hole 2**: `dig @localhost -p 9053 google.com`

## Network Isolation

Each Pi-hole runs on its own Docker network (`pihole_1_net` and `pihole_2_net`) to ensure proper isolation and prevent conflicts between the two instances.
