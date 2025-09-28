FROM jenkins/jenkins:lts-jdk17

USER root
RUN apt-get update && apt-get install -y curl gnupg lsb-release git jq \
 && curl -fsSL https://download.docker.com/linux/debian/gpg | gpg --dearmor -o /usr/share/keyrings/docker.gpg \
 && echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker.gpg] https://download.docker.com/linux/debian $(. /etc/os-release; echo $VERSION_CODENAME) stable" > /etc/apt/sources.list.d/docker.list \
 && apt-get update && apt-get install -y docker-ce-cli \
 && rm -rf /var/lib/apt/lists/*

RUN jenkins-plugin-cli --plugins \
  docker-workflow pipeline-stage-view audit-trail

USER jenkins
