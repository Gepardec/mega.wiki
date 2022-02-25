1. Login in OpenShift: https://manage.cloud.itandtel.at/console/
2. DB-Pod in jeweiligem Projekt (mega-dev, mega-test) suchen.
3. Login-Command kopieren
4. `oc login ...` in Shell
5. `oc project <project>`
6. `oc port-forward <db-pod-id> 5432:5432`
7. `mvn liquibase:dropAll`
8. MEGA starten mit forgewardeter DB (Schema wird erzeugt und User geladen)
9. Postman-Suite ausführen
10. Es sollten in der DB alle Einträge für das letzte Monat erstellt sein.
11. Daten über das Frontend prüfen.