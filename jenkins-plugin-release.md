# Links
* https://wiki.jenkins-ci.org/display/JENKINS/Gitlab+Logo+Plugin
* https://wiki.jenkins-ci.org/display/JA/Hosting+plugins
* Maven
  * http://repo.jenkins-ci.org/releases/org/jenkins-ci/plugins/gitlab-logo/
  * http://maven.jenkins-ci.org/content/repositories/releases/org/jenkins-ci/plugins/gitlab-logo/
* https://updates.jenkins-ci.org/current/update-center.json
* https://github.com/sue445/jenkins-chatwork-plugin/wiki

# Commands
## Develop
```bash
mvn hpi:run
```

http://localhost:8080/jenkins/

## Release
```bash
mvn release:prepare release:perform
```

If failed

```bash
mvn org.apache.maven.plugins:maven-release-plugin:2.5:prepare org.apache.maven.plugins:maven-release-plugin:2.5:perform 
```

cf. https://groups.google.com/forum/#!topic/jenkinsci-ja/kbhtt_pHHSg