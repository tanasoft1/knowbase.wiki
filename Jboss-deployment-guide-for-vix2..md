# JBoss EAP 8 Deployment Guide

This document provides detailed instructions for deploying Red Hat JBoss Enterprise Application Platform (EAP) 8 on a Linux-based environment. Follow these steps to ensure a secure and successful deployment.

## Prerequisites

- A Red Hat account with an active subscription or evaluation access to download JBoss EAP 8.
- SSH access to the deployment server with sufficient permissions (e.g., ability to install software and manage services).
- A compatible database (e.g., PostgreSQL) installed and accessible from the deployment server.
- Java Development Kit (JDK) 17 installed and configured on the server.

---

## Step 1: Download JBoss EAP 8

1. Log in to your Red Hat account.
2. Visit the [JBoss EAP 8 download page](https://docs.redhat.com/en/documentation/red_hat_jboss_enterprise_application_platform/8.0/html/red_hat_jboss_enterprise_application_platform_installation_methods/jboss-eap-8-installation-methods_default#jboss-eap-8-installation-methods_default).
3. Download the appropriate installer package (e.g., ZIP or JAR) for your environment.

**Note:** A valid Red Hat subscription or evaluation access is required to download the installer.

---

## Step 2: Transfer the Installer to the Deployment Server

Securely transfer the downloaded file from your local machine to the deployment server using a protocol like SCP or SFTP.

### Example Using SCP:
```bash
scp jboss-eap-8.0.0.zip user@deployment-server:/opt/installers
```

**Notes:**
- Replace `user` with your server username and `/opt/installers` with your desired directory.
- Alternatively, use SFTP if SCP is unavailable or not preferred:
  ```bash
  sftp user@deployment-server
  put jboss-eap-8.0.0.zip /opt/installers
  ```

---

## Step 3: Install JBoss EAP 8

1. Log in to the deployment server via SSH.
2. Navigate to the directory containing the transferred file:
   ```bash
   cd /opt/installers
   ```
3. Extract the ZIP file to your preferred installation directory:
   ```bash
   unzip jboss-eap-8.0.0.zip -d /opt/jboss
   ```

**Note:** Adjust the installation path (e.g., `/opt/jboss`) based on your environment or organizational standards.

---

## Step 4: Configure the Database Connection

Edit the `standalone.xml` file to configure database connections for your application.

1. Locate the configuration file at `/opt/jboss/jboss-eap-8.0/standalone/configuration/standalone.xml`.
2. Add the following datasource configurations inside the `<datasources>` tag, modifying values as needed:

```xml
<xa-datasource jndi-name="java:/vix" pool-name="vix" enabled="true" use-java-context="true" use-ccm="true">
    <xa-datasource-property name="Url">
        jdbc:postgresql://192.168.2.151:5432/vix2_staging
    </xa-datasource-property>
    <driver>PostgreJDBCDriver</driver>
    <xa-pool>
        <min-pool-size>40</min-pool-size>
        <max-pool-size>200</max-pool-size>
        <prefill>true</prefill>
        <flush-strategy>IdleConnections</flush-strategy>
        <is-same-rm-override>false</is-same-rm-override>
        <interleaving>false</interleaving>
        <pad-xid>false</pad-xid>
        <wrap-xa-resource>false</wrap-xa-resource>
    </xa-pool>
    <security>
        <user-name>postgres</user-name>
        <password>password</password>
    </security>
    <validation>
        <validate-on-match>false</validate-on-match>
        <background-validation>false</background-validation>
    </validation>
    <timeout>
        <idle-timeout-minutes>1</idle-timeout-minutes>
    </timeout>
    <statement>
        <prepared-statement-cache-size>100</prepared-statement-cache-size>
        <share-prepared-statements>true</share-prepared-statements>
    </statement>
</xa-datasource>
<xa-datasource jndi-name="java:/org" pool-name="org" enabled="true" use-java-context="true" use-ccm="true">
    <xa-datasource-property name="Url">
        jdbc:postgresql://192.168.2.151:5432/vix2_staging
    </xa-datasource-property>
    <driver>PostgreJDBCDriver</driver>
    <xa-pool>
        <min-pool-size>10</min-pool-size>
        <max-pool-size>100</max-pool-size>
        <prefill>true</prefill>
        <flush-strategy>IdleConnections</flush-strategy>
        <is-same-rm-override>false</is-same-rm-override>
        <interleaving>false</interleaving>
        <pad-xid>false</pad-xid>
        <wrap-xa-resource>false</wrap-xa-resource>
    </xa-pool>
    <security>
        <user-name>postgres</user-name>
        <password>password</password>
    </security>
    <validation>
        <validate-on-match>false</validate-on-match>
        <background-validation>false</background-validation>
    </validation>
    <timeout>
        <idle-timeout-minutes>1</idle-timeout-minutes>
    </timeout>
    <statement>
        <prepared-statement-cache-size>100</prepared-statement-cache-size>
        <share-prepared-statements>true</share-prepared-statements>
    </statement>
</xa-datasource>
```

**Security Recommendation:**
- Avoid hardcoding sensitive credentials (e.g., username and password) in `standalone.xml`. Use a vault solution (e.g., JBoss Vault) or environment variables to manage them securely.

**Note:** Configuration may vary for databases other than PostgreSQL (e.g., MySQL, Oracle). Refer to the JBoss EAP documentation for specific adjustments.

---

## Step 5: Configure Socket Bindings

Configure the socket bindings to expose JBoss services and avoid port conflicts.

1. In `standalone.xml`, locate the `<socket-binding-group>` tag.
2. Ensure it matches the following configuration, adjusting ports if necessary:

```xml
<socket-binding-group name="standard-sockets" default-interface="public" port-offset="${jboss.socket.binding.port-offset:0}">
    <socket-binding name="ajp" port="${jboss.ajp.port:8009}"/>
    <socket-binding name="http" port="${jboss.http.port:8080}"/>
    <socket-binding name="https" port="${jboss.https.port:8443}"/>
    <socket-binding name="management-http" interface="management" port="${jboss.management.http.port:9990}"/>
    <socket-binding name="management-https" interface="management" port="${jboss.management.https.port:9993}"/>
    <socket-binding name="management-native" interface="management" port="${jboss.management.native.port:9999}"/>
    <socket-binding name="txn-recovery-environment" port="4712"/>
    <socket-binding name="txn-status-manager" port="4713"/>
    <outbound-socket-binding name="mail-smtp">
        <remote-destination host="${jboss.mail.server.host:localhost}" port="${jboss.mail.server.port:25}"/>
    </outbound-socket-binding>
</socket-binding-group>
```

**Notes:**
- Port `9999` is used for the native management interface, not for EAR file deployment. Application deployment typically occurs via the HTTP interface (port `9990` by default).
- Verify that all specified ports are free using:
  ```bash
  netstat -tuln | grep <port>
  ```

---

## Step 6: Configure Management Interfaces

Correct and configure the management interfaces for secure administration.

1. In `standalone.xml`, locate the `<management-interfaces>` tag.
2. Update it to the following:

```xml
<management-interfaces>
    <http-interface security-realm="ManagementRealm">
        <http-upgrade enabled="true"/>
        <socket-binding http="management-http"/>
    </http-interface>
    <native-interface security-realm="ManagementRealm">
        <socket-binding native="management-native"/>
    </native-interface>
</management-interfaces>
```

**Note:** This configuration enables both HTTP (port `9990`) and native (port `9999`) management interfaces.

---

## Step 7: Install the PostgreSQL JDBC Driver

Add the PostgreSQL JDBC driver as a module in JBoss EAP.

1. Download the PostgreSQL JDBC driver (e.g., `postgresql-42.7.2.jar`) from the [official site](https://jdbc.postgresql.org/download.html).
   - Check for the latest version compatible with your PostgreSQL database and JBoss EAP 8.
2. Create the module directory:
   ```bash
   mkdir -p /opt/jboss/jboss-eap-8.0/modules/postgre/jdbc/main
   ```
3. Copy the JAR file to the module directory:
   ```bash
   cp postgresql-42.7.2.jar /opt/jboss/jboss-eap-8.0/modules/postgre/jdbc/main/
   ```
4. In the same directory, create a `module.xml` file with the following content:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<module xmlns="urn:jboss:module:1.0" name="postgre.jdbc">
    <resources>
        <resource-root path="postgresql-42.7.2.jar"/>
    </resources>
    <dependencies>
        <module name="javax.api"/>
        <module name="javax.transaction.api"/>
    </dependencies>
</module>
```

**Note:** Update the `path` attribute in `module.xml` if you use a different JAR version.

---

## Step 8: Configure JBoss EAP as a Systemd Service

Set up JBoss EAP to run as a systemd service for production environments.

1. Create a service file at `/etc/systemd/system/jboss-eap.service`:
   ```bash
   sudo vi /etc/systemd/system/jboss-eap.service
   ```
2. Add the following content, adjusting paths and user details:

```ini
[Unit]
Description=JBoss EAP 8 Application Server
After=network.target

[Service]
User=jbossuser
Group=jbossgroup
WorkingDirectory=/opt/jboss/jboss-eap-8.0/bin
ExecStart=/bin/bash -c "export JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64; export JBOSS_HOME=/opt/jboss/jboss-eap-8.0; ./standalone.sh -b 0.0.0.0 -Djboss.server.config.dir=$JBOSS_HOME/standalone/configuration -Djboss.home.dir=$JBOSS_HOME -Djboss.home=$JBOSS_HOME"
ExecStop=/bin/kill -SIGTERM $MAINPID
SuccessExitStatus=0 143
TimeoutStopSec=30
StandardOutput=journal
StandardError=journal
PIDFile=/run/jboss-eap.pid

[Install]
WantedBy=multi-user.target
```

**Notes:**
- Replace `jbossuser` and `jbossgroup` with the appropriate Linux user and group.
- Ensure `JAVA_HOME` points to your JDK 17 installation (verify with `java -version`).
- Adjust `JBOSS_HOME` and `WorkingDirectory` to match your installation path.

---

## Step 9: Start and Enable the JBoss EAP Service

1. Reload the systemd daemon to recognize the new service:
   ```bash
   sudo systemctl daemon-reload
   ```
2. Start the JBoss EAP service:
   ```bash
   sudo systemctl start jboss-eap.service
   ```
3. Enable the service to start on boot:
   ```bash
   sudo systemctl enable jboss-eap.service
   ```
4. Verify the service status:
   ```bash
   sudo systemctl status jboss-eap.service
   ```

**Troubleshooting:**
- Check logs if the service fails to start:
  ```bash
  journalctl -u jboss-eap.service
  ```

---

## Conclusion

Your JBoss EAP 8 instance is now deployed and running as a service. Test the deployment by accessing the management interface (e.g., `http://<server-ip>:9990`) and deploying your EAR files as needed.
