<html><head></head><body><div contenteditable="true" class="ProseMirror" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><h1 style="font-family: Google Sans, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Jenkins CI/CD Pipeline: Blue/Green Deployment</h1><p style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">This document provides a comprehensive overview of a Jenkins declarative pipeline designed for <strong style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Blue/Green deployment</strong> of a JBoss-based application. The pipeline automates the build, test, and zero-downtime deployment process by switching traffic between two identical environments, a "Blue" environment (JBoss A) and a "Green" environment (JBoss B).</p><h2 style="font-family: Google Sans, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Prerequisites</h2><p style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Before running this pipeline, ensure the following tools and configurations are in place on your Jenkins server and the target deployment machine.</p><ul style="padding-inline-start: 32px; font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><li style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><p style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><strong style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Jenkins Plugins:</strong></p><ul style="padding-inline-start: 32px; font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><li style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><p style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><code style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Git Plugin</code></p></li><li style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><p style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><code style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Maven Integration Plugin</code></p></li><li style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><p style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><code style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">SSH Agent Plugin</code> (highly recommended for secure credential management)</p></li></ul></li><li style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><p style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><strong style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Jenkins Tools:</strong></p><ul style="padding-inline-start: 32px; font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><li style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><p style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Maven 3.9.8 configured in Jenkins' Global Tool Configuration.</p></li><li style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><p style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">JDK 17.0.11 configured in Jenkins' Global Tool Configuration.</p></li></ul></li><li style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><p style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><strong style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Server Configuration (on <code style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">192.168.2.150</code>):</strong></p><ul style="padding-inline-start: 32px; font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><li style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><p style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">SSH access for the <code style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">vix2</code> user with an SSH key configured in Jenkins.</p></li><li style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><p style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><code style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">sshpass</code> utility installed (used in this pipeline, but <strong style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">not recommended</strong> for production).</p></li><li style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><p style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">JBoss EAP instances running on separate ports (<code style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">8080</code> for JBoss A and <code style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">8180</code> for JBoss B).</p></li><li style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><p style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Nginx configured as a reverse proxy to switch traffic between the two JBoss instances.</p></li><li style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><p style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">The following shell scripts located in <code style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">/home/vix2/</code>:</p><ul style="padding-inline-start: 32px; font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><li style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><p style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><code style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">nginx_switch_blue.sh</code></p></li><li style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><p style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><code style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">nginx_switch_green.sh</code></p></li><li style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><p style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><code style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">cleaner.sh</code></p></li><li style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><p style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><code style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">health_check.sh</code></p></li><li style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><p style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><code style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">final_health_check.sh</code></p></li></ul></li></ul></li></ul><h2 style="font-family: Google Sans, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Pipeline Breakdown</h2><h3 style="font-family: Google Sans, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">1. Git</h3><p style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">This stage checks out the <code style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">main</code> branch from the specified GitHub repository using the <code style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">sshkeygithub</code> credentials.</p><pre style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><code style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">stage('Git') {
    steps {
        git branch: 'main', credentialsId: 'sshkeygithub', url: 'git@github.com:TomJerry-6757/vix_ear.git'
    }
}
<br class="ProseMirror-trailingBreak" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></code></pre><h3 style="font-family: Google Sans, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">2. Build</h3><p style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">The <code style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Build</code> stage compiles the application using Maven. It runs the <code style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">clean install</code> goals with a specific final name for the EAR file and uses a custom <code style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">prod-pom.xml</code>.</p><pre style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><code style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">stage('Build') {
    steps {
        sh 'mvn clean install -Dfinal.name=vix.ear -f prod-pom.xml'
    }
}
<br class="ProseMirror-trailingBreak" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></code></pre><h3 style="font-family: Google Sans, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">3. Blue/Green Deployment</h3><p style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">This is the core stage of the pipeline, handling the entire zero-downtime deployment process. It uses a <code style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">script</code> block to define variables and execute a series of SSH commands to manage the deployment.</p><h4 style="font-family: Google Sans, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Variables</h4>
Variable | Description
-- | --
jbossUser | The SSH user on the target host.
jbossHost | The IP address of the JBoss server.
nginxHost | The IP address of the Nginx server (in this case, the same as jbossHost).
jbossAPath | The home directory of the JBoss A instance.
jbossBPath | The home directory of the JBoss B instance.
jbossAService | The name of the JBoss A systemd service.
jbossBService | The name of the JBoss B systemd service.
jbossAPort | The port for the JBoss A instance.
jbossBPort | The port for the JBoss B instance.
earFileName | The name of the EAR file to deploy.
earFilePath | The path to the EAR file relative to the workspace.

<h4 style="font-family: Google Sans, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Deployment Workflow</h4><ol style="padding-inline-start: 32px; font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><li style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><p style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><strong style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Initial Setup:</strong> The pipeline first ensures Nginx is pointing to the "Blue" environment (JBoss A) to guarantee a stable starting point.</p></li><li style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><p style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><strong style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Deploy to Green:</strong> It then deploys the new application artifact (<code style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">vix.ear</code>) to the inactive "Green" environment (JBoss B). This involves stopping the service, cleaning the deployment folder, copying the new EAR file, and restarting the service.</p></li><li style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><p style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><strong style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Health Check:</strong> A health check is performed on the JBoss B instance to ensure it is running and the application is deployed successfully before proceeding.</p></li><li style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><p style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><strong style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Traffic Cutover:</strong> Nginx is instructed to switch traffic from the "Blue" (JBoss A) to the "Green" (JBoss B) environment. At this point, all new user requests are served by the updated application.</p></li><li style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><p style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><strong style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Update Blue (in background):</strong> With live traffic now on the "Green" environment, the "Blue" environment is updated with the new application artifact in the background, preparing it for the next deployment.</p></li><li style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><p style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><strong style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Traffic Rollback:</strong> Once JBoss A is updated and a final health check passes, Nginx switches traffic back to JBoss A.</p></li><li style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><p style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><strong style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Final Cleanup:</strong> The now inactive "Green" environment (JBoss B) is stopped to save resources.</p></li></ol><h4 style="font-family: Google Sans, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Rollback Mechanism</h4><p style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">The pipeline includes a robust <code style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">try...catch</code> block. If any step within the deployment fails (e.g., a copy fails, or the health check times out), the <code style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">catch</code> block is triggered. It attempts to immediately revert Nginx traffic back to the "Blue" environment (JBoss A), which is assumed to be stable, to prevent a service outage. It then fails the build with an error message, requiring manual intervention.</p><h2 style="font-family: Google Sans, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Shell Script Contents</h2><p style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">The following are the contents of the shell scripts used by the pipeline to perform its deployment steps.</p><h3 style="font-family: Google Sans, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><code style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">nginx_switch_blue.sh</code></h3><p style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">This script uses <code style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">sed</code> to find and uncomment the Nginx server line for JBoss A (port 8080) and comment out the line for JBoss B (port 8180). It then tests the configuration and reloads Nginx to apply the change.</p><pre style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><code style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">#!/bin/bash
# Switch Nginx to JBoss A (Blue)
set -e

echo "Switching Nginx to JBoss A (Blue)..."
# Ensure Green is commented out
sudo sed -i 's/^ *server 192.168.2.150:8180;/# server 192.168.2.150:8180;/' /etc/nginx/sites-available/vix_ear.conf
# Ensure Blue is uncommented
sudo sed -i 's/^ *# *server 192.168.2.150:8080;/server 192.168.2.150:8080;/' /etc/nginx/sites-available/vix_ear.conf
sudo nginx -t || { echo "NGINX configuration test failed"; exit 1; }
sleep 2
sudo nginx -s reload
echo "Nginx switched to Blue."
<br class="ProseMirror-trailingBreak" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></code></pre><h3 style="font-family: Google Sans, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><code style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">nginx_switch_green.sh</code></h3><p style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">This script performs the reverse of the blue switch. It comments out the Nginx server line for JBoss A and uncomments the line for JBoss B, then reloads the configuration.</p><pre style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><code style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">#!/bin/bash
# Switch Nginx to JBoss B (Green)
set -e

echo "Switching Nginx to JBoss B (Green)..."
# Ensure Blue is commented out
sudo sed -i 's/^ *server 192.168.2.150:8080;/# server 192.168.2.150:8080;/' /etc/nginx/sites-available/vix_ear.conf
# Ensure Green is uncommented
sudo sed -i 's/^ *# *server 192.168.2.150:8180;/server 192.168.2.150:8180;/' /etc/nginx/sites-available/vix_ear.conf
sudo nginx -t || { echo "NGINX configuration test failed"; exit 1; }
sleep 2
sudo nginx -s reload
echo "Nginx switched to Green."
<br class="ProseMirror-trailingBreak" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></code></pre><h3 style="font-family: Google Sans, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><code style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">cleaner.sh</code></h3><p style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">This script is responsible for preparing a JBoss instance for a new deployment. It stops the specified systemd service, removes all old deployment files (<code style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">.ear</code>, <code style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">.war</code>, etc.) and temporary files, and cleans the <code style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">&lt;deployments&gt;</code> section in the <code style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">standalone.xml</code> file to ensure a clean slate.</p><pre style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><code style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">#!/bin/bash

# Usage: ./cleaner.sh &lt;JBOSS_HOME_PATH&gt; &lt;JBOSS_SERVICE_NAME&gt;
# Example: ./cleaner.sh /home/vix2/jboss-a jboss-eap-a

JBOSS_HOME="$1"
JBOSS_SERVICE_NAME="$2"

echo "Stopping JBoss EAP service: ${JBOSS_SERVICE_NAME}..."
sudo systemctl stop "${JBOSS_SERVICE_NAME}" || { echo "Failed to stop JBoss service. Exiting."; exit 1; }

echo "Cleaning JBoss deployment directories..."
rm -rf "${JBOSS_HOME}/standalone/deployments/*"
rm -rf "${JBOSS_HOME}/standalone/lib/*"
rm -rf "${JBOSS_HOME}/standalone/tmp/*"

echo "Cleaning JBoss standalone.xml deployments section..."
cd "${JBOSS_HOME}/standalone/configuration"
sed -i '/&lt;deployments&gt;/,/&lt;\/deployments&gt;/d;' ./standalone.xml

echo "Starting JBoss EAP service: ${JBOSS_SERVICE_NAME}..."
# sudo systemctl start "${JBOSS_SERVICE_NAME}" || { echo "Failed to start JBoss service. Exiting."; exit 1; }

# echo "Waiting 25 seconds for JBoss to start..."
# sleep 25
<br class="ProseMirror-trailingBreak" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></code></pre><h3 style="font-family: Google Sans, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><code style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">health_check.sh</code></h3><p style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">This script performs a robust health check on a specific JBoss instance. It uses a loop to repeatedly send a <code style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">POST</code> request to the <code style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">/vix.web/app</code> endpoint and waits for a 200 HTTP response. It will retry up to 35 times with a 15-second interval between attempts before failing.</p><pre style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><code style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">#!/bin/bash

# health_check.sh
# Checks the health of a JBoss instance via a POST endpoint.
# Usage: ./health_check.sh &lt;port&gt; &lt;jboss_host_ip&gt;

PORT=$1
JBOSS_HOST_IP=$2 # This will be the IP of the JBoss server itself (e.g., 192.168.2.150)

if [ -z "$PORT" ] || [ -z "$JBOSS_HOST_IP" ]; then
    echo "Usage: $0 &lt;port&gt; &lt;jboss_host_ip&gt;"
    exit 1
fi

HEALTH_URL="http://${JBOSS_HOST_IP}:${PORT}/vix.web/app"
DATA='[{"appVersion": "1.0.0"}]'

# Define headers as an array to make the curl command cleaner
HEADERS=(
    'org: public'
    'channel: 1'
    'func: 40010058'
    'Content-Type: application/json'
)

MAX_ATTEMPTS=35
SLEEP_INTERVAL=15

echo "Starting health check for JBoss on ${JBOSS_HOST_IP}:${PORT}..."

for i in $(seq 1 $MAX_ATTEMPTS); do
    echo "Attempt $i/$MAX_ATTEMPTS for ${HEALTH_URL}..."
    HTTP_CODE=$(curl --location --request POST "${HEALTH_URL}" \
        --header "${HEADERS[0]}" \
        --header "${HEADERS[1]}" \
        --header "${HEADERS[2]}" \
        --header "${HEADERS[3]}" \
        --data "${DATA}" \
        --write-out '%{http_code}' --silent --output /dev/null --max-time 30) # Max 30 seconds for curl itself

    if [ "$HTTP_CODE" -eq 200 ]; then
        echo "Health check successful: HTTP ${HTTP_CODE} received."
        exit 0 # Success
    else
        echo "Health check failed with HTTP ${HTTP_CODE}. Retrying in ${SLEEP_INTERVAL} seconds..."
        sleep $SLEEP_INTERVAL
    fi
done

echo "Health check failed after $MAX_ATTEMPTS attempts for ${HEALTH_URL}."
exit 1 # Failure
<br class="ProseMirror-trailingBreak" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></code></pre><h3 style="font-family: Google Sans, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><code style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">final_health_check.sh</code></h3><p style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">This script performs a final, user-facing health check on the application <em style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">through Nginx</em>. It uses <code style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">curl</code> with a similar retry loop but also checks the JSON response body to ensure a successful <code style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">msgCode</code> is present, adding another layer of verification.</p><pre style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><code style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">#!/bin/bash

# final_health_check.sh
# Performs a user-facing health check on the application via Nginx.
# This script is intended to be called by the CI/CD pipeline after
# switching traffic to ensure the application is fully ready.

# --- Configuration ---
# The user-facing URL (via Nginx)
USER_FACING_URL="http://192.168.2.150/vix.web/app"

# Headers required for the health check request
HEADERS=(
    "-H" "org: public"
    "-H" "channel: 1"
    "-H" "func: 40010058"
    "-H" "Content-Type: application/json"
)

# JSON payload for the request
DATA='[{"appVersion": "1.0.0"}]'

# Retry configuration
MAX_RETRIES=15
RETRY_DELAY_SECONDS=10 # Check every 10 seconds

# --- Execution ---
echo "Starting final user-facing health check for URL: ${USER_FACING_URL}"

for (( i=1; i&lt;=MAX_RETRIES; i++ )); do
    echo "Attempt ${i}/${MAX_RETRIES}..."

    # Perform the curl request
    # -s: silent (no progress meter)
    # -S: show errors
    # -f: fail on HTTP error codes (makes curl exit with error code)
    # -w '\n%{http_code}': Write a newline and the HTTP response code to stderr
    # -o /tmp/healthcheck_response_$$.txt: Save the response body to a temporary file
    # 2&gt;&amp;1: Redirect stderr (containing the code) to stdout so we can capture it
    # | tail -n 1: Get the last line, which should be the HTTP code
    RESPONSE=$(mktemp)
    HTTP_CODE=$(curl -s -S -f -w '\n%{http_code}' -o "$RESPONSE" "${HEADERS[@]}" --data "${DATA}" "${USER_FACING_URL}" 2&gt;&amp;1 | tail -n 1)
    CURL_EXIT_CODE=$?

    # Read the response body from the temp file
    RESPONSE_BODY=$(cat "$RESPONSE")
    rm -f "$RESPONSE" # Clean up the temporary file

    # Debug: Print the captured code and body (optional, remove if too verbose)
    # echo "DEBUG: Captured HTTP Code: '$HTTP_CODE'"
    # echo "DEBUG: Captured Response Body (first 200 chars): '${RESPONSE_BODY:0:200}'"

    # Check if curl succeeded and the HTTP code is 200
    if [[ $CURL_EXIT_CODE -eq 0 &amp;&amp; "$HTTP_CODE" == "200" ]]; then
        # Optional: Check if the response body contains expected content
        # This makes the check more robust. Adjust the grep pattern as needed.
        # For example, check if msgCode is SUCC
        if echo "$RESPONSE_BODY" | grep -q '"msgCode":"SUCC"'; then
            echo "SUCCESS: Final health check passed."
            echo "        URL: ${USER_FACING_URL}"
            echo "        HTTP Code: ${HTTP_CODE}"
            echo "        Response indicates success (msgCode: SUCC)."
            exit 0 # Success
        else
            echo "FAILED: curl succeeded and returned HTTP 200, but response body check failed."
            echo "      Response body did not contain expected success indicator (msgCode: SUCC)."
            echo "      Response body (first 200 chars): '${RESPONSE_BODY:0:200}'..."
        fi
    else
        # curl failed (network error, timeout) or HTTP error code received
        echo "FAILED: curl command failed or received non-200 HTTP code."
        echo "      curl exit code: $CURL_EXIT_CODE"
        echo "      HTTP code received: $HTTP_CODE"
        # Optionally print part of the response if it's not purely an error message
        if [[ $CURL_EXIT_CODE -ne 0 ]]; then
            echo "      curl error message: $HTTP_CODE" # The error message is captured in HTTP_CODE when curl fails
        else
            echo "      Response body (first 200 chars): '${RESPONSE_BODY:0:200}'..."
        fi
    fi

    echo "Retrying in ${RETRY_DELAY_SECONDS} seconds..."
    # Wait before retrying
    sleep $RETRY_DELAY_SECONDS
done

# If the loop completes, all retries failed
echo "FAILED: Final health check failed after ${MAX_RETRIES} attempts."
echo "The application might not be fully ready via Nginx, or the health check criteria are not met."
exit 1 # Failure
<br class="ProseMirror-trailingBreak" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></code></pre><h2 style="font-family: Google Sans, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">⚠️ Security Warning</h2><p style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">This pipeline uses <code style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">sshpass</code> to provide the password directly in the shell commands. <strong style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">This is an insecure practice.</strong> It exposes your password in plain text within the Jenkins logs and pipeline definition. For production environments, it is strongly recommended to use a more secure method like the <strong style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Jenkins <code style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">withCredentials</code> block</strong> with an SSH key, which is already configured in your Git stage.</p></div></body></html>