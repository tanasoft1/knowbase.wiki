# Prometheus Node Exporter Setup Guide

This guide walks you through downloading, installing, and running the **Prometheus Node Exporter** on a Linux system, and configuring your main **Prometheus host** to scrape metrics from it. The steps assume a Linux environment and use the latest Node Exporter version available at the time of writing (replace with the latest version as needed).

---

## Step 1: Download and Install Node Exporter

1. **Check the Latest Version**:
   - Visit the [Prometheus Node Exporter releases page](https://github.com/prometheus/node_exporter/releases) to find the latest version (e.g., `v1.8.2`).

2. **Download Node Exporter**:
   - On the target machine (where Node Exporter will run), download the binary for your architecture (e.g., Linux AMD64). Replace `<VERSION>` with the latest version number.

     ```bash
     wget https://github.com/prometheus/node_exporter/releases/download/v<VERSION>/node_exporter-<VERSION>.linux-amd64.tar.gz
     ```

     Example:
     ```bash
     wget https://github.com/prometheus/node_exporter/releases/download/v1.8.2/node_exporter-1.8.2.linux-amd64.tar.gz
     ```

3. **Extract the Tarball**:
   - Unpack the downloaded file:

     ```bash
     tar xvfz node_exporter-<VERSION>.linux-amd64.tar.gz
     ```

     This creates a directory like `node_exporter-<VERSION>.linux-amd64`.

4. **Move the Binary**:
   - Move the `node_exporter` binary to a system directory for easy access:

     ```bash
     cd node_exporter-<VERSION>.linux-amd64
     sudo mv node_exporter /usr/local/bin/
     ```

5. **Verify Installation**:
   - Confirm the binary is installed and executable:

     ```bash
     node_exporter --version
     ```

     You should see version information.

---

## Step 2: Run Node Exporter

1. **Run Node Exporter Manually (for Testing)**:
   - Start Node Exporter to verify it works. It exposes metrics on port `9100` by default:

     ```bash
     /usr/local/bin/node_exporter
     ```

     Check the logs to confirm it’s listening on `:9100`.

2. **Set Up Node Exporter as a Service (Recommended for Production)**:
   - Configure Node Exporter to run as a systemd service for automatic startup and failure recovery.
   - Create a service file:

     ```bash
     sudo vi /etc/systemd/system/node_exporter.service
     ```

   - Add the following content:

     ```ini
     [Unit]
     Description=Prometheus Node Exporter
     After=network.target

     [Service]
     User=nobody
     ExecStart=/usr/local/bin/node_exporter
     Restart=on-failure

     [Install]
     WantedBy=multi-user.target
     ```

   - Save and exit, then enable and start the service:

     ```bash
     sudo systemctl daemon-reload
     sudo systemctl enable node_exporter
     sudo systemctl start node_exporter
     ```

   - Verify the service is running:

     ```bash
     sudo systemctl status node_exporter
     ```

---

## Step 3: Configure Prometheus to Scrape Node Exporter

1. **Locate Your Prometheus Configuration File**:
   - On the Prometheus host, find the `prometheus.yml` file, typically at `/etc/prometheus/prometheus.yml`.

2. **Edit the Configuration**:
   - Open the `prometheus.yml` file:

     ```bash
     sudo vi /etc/prometheus/prometheus.yml
     ```

   - Add a new scrape configuration under `scrape_configs`. If Node Exporter runs on the same host as Prometheus, use `localhost:9100`. Otherwise, replace `localhost` with the target host’s IP or hostname.

     ```yaml
     global:
       scrape_interval: 15s

     scrape_configs:
       - job_name: 'prometheus'
         static_configs:
           - targets: ['localhost:9090']
       - job_name: 'node_exporter'
         static_configs:
           - targets: ['localhost:9100']
     ```

     Example for a remote host:
     ```yaml
     - job_name: 'node_exporter'
       static_configs:
         - targets: ['192.168.1.100:9100']
     ```

3. **Validate the Configuration**:
   - Check the syntax of `prometheus.yml`:

     ```bash
     promtool check config /etc/prometheus/prometheus.yml
     ```

     Fix any errors before proceeding.

4. **Restart Prometheus**:
   - Apply changes by restarting Prometheus:

     ```bash
     sudo systemctl restart prometheus
     ```

     Or, if running manually:

     ```bash
     pkill prometheus
     ./prometheus --config.file=prometheus.yml
     ```

5. **Verify Scraping**:
   - Open the Prometheus web UI at `http://<prometheus_host>:9090/targets`.
   - Check that the `node_exporter` target (e.g., `localhost:9100`) is listed and shows as `UP`.

6. **Query Metrics**:
   - In the Prometheus UI (`http://<prometheus_host>:9090/graph`), query `node_cpu_seconds_total` to confirm Node Exporter metrics are being scraped.

---

## Next Steps

- **Firewall**: If Node Exporter is on a remote host, ensure port `9100` is open (e.g., using `firewalld` or `iptables`).
- **Grafana**: Visualize metrics by setting up Grafana and importing the “Node Exporter Full” dashboard (ID: 1860).
- **Troubleshooting**: Check service logs (`journalctl -u node_exporter`) or Prometheus target status if issues arise.

For further assistance, refer to the [Prometheus documentation](https://prometheus.io/docs/) or contact your system administrator.
