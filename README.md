# Hostname
hostname

# Hostname with more details
hostnamectl

# Show all network interfaces and IP addresses (Recommended)
ip addr show

# Show only IP addresses (short version)
ip -brief addr

# Alternative (older tool)
ifconfig

# Show routing table
ip route

# Show default gateway
ip route | grep default

# Modern way (Recommended)
ip neigh

# Traditional ARP command
sudo arp -a

# Show active connections and listening ports (Recommended)
ss -tuln

# Show established connections
ss -t

# Alternative using netstat
sudo netstat -tuln

# Check DNS resolution
nslookup google.com

# Test internet connectivity
ping -c 4 google.com

# Check path to destination
traceroute google.com

# Quick network status summary
echo "=== Hostname ===" && hostname && \
echo -e "\n=== IP Addresses ===" && ip addr show && \
echo -e "\n=== Active Connections ===" && ss -tuln && \
echo -e "\n=== Neighbors ===" && ip neigh
ls