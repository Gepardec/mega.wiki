## Release-Version erstellen

* develop-Branch auschecken
* git pull
* Unit-Tests ausführen:
`mvn clean compile test`
* master-Branch auschecken
* develop in master mergen
* Revision im pom.xml hochziehen (major.minor.patch) -> patch-Version nur bei hotfix-Branches hochziehen.
* Branch release/<major>.<minor>.<patch> erstellen
* release-branch pushen -> wird vom Jenkins gebaut
* master-Branch auschecken
* Tag mit Revision erstellen:
`git tag -a <major>.<minor>.<patch> -m 'Release <major>.<minor>.<patch>`
* Tag pushen:
`git push origin <major>.<minor>.<patch>`
* Jenkins Deployment:
   - branch: master
   - stage: dev/test/prod (prod nur in Abstimmung mit Werner Bruckmüller)
   - version: <major>.<minor>.<patch>
* Nach dem Deployment release-Branch in master- und develop-Branch mergen.
* Nach dem Merge -> alte release-Branches löschen. Der Aktuellste bleibt bestehen.