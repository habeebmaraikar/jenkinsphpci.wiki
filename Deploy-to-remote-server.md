**Java:**
- `path     : /opt/apache-tomcat-8.5.15/webapps`
- `url     : http://localhost:8080`

**PHP:**
- `path    : /opt/www`
- `url        : http://localhost:8090`

**Node:**
- `path    : /opt/node`
- `url        : http://localhost:8095`

**Html:**
- `path    : /opt/html`
- `url        : http://localhost:8099`

### User to push your build through : builder
**Scp example:**
- `scp foo.html builder@localhost:/opt/html`

**Rsync example:**
- `rsync -r -avz -e ssh foo.html builder@localhost:/opt/html`
- `rsync -r -avz -e ssh src/* builder@localhost:/opt/www/Project2`


**Jenkins jobs dir:**
- `/var/lib/jenkins/jobs`

**Jenkins workspace dir:**
- `/var/lib/jenkins/workspace`