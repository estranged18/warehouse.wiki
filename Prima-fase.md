# Creazione dell'applicazione di esempio
Tramite [JHipster](https://www.jhipster.tech/) e' stata creata una applicazione web composta da un service layer Java, un layer di persistenza dati basato su un database relazionale, e un front-end web. Ho seguito il wizard e scelto i seguenti tool:

![](https://imgur.com/RgYB9mi.png)

Il sorgente generato e' stato compilato ed eseguito in locale, sono stati effettuati test di unita' e test end-to-end.

# Implementazione di una pipeline CI/CD per Warehouse
Il sorgente dell'applicazione e' stato caricato sul [repository](https://github.com/estranged18/warehouse) e tramite le GitHub actions e' stato sviluppato un [workflow](https://github.com/estranged18/warehouse/blob/master/.github/workflows/java-CI-CD-with-maven-%5Bmaster%5D.yml) per la Continuous Integration. Ad ogni commit sul master branch viene eseguita in modo automatico una sequenza di test che valida il commit stesso; le modifiche possono essere integrate al sorgente, soltanto se tutti gli step hanno esito positivo:

![](https://imgur.com/utj5VyU.png)

I jobs del workflow sono i seguenti:
* Compilazione del codice ed esecuzione di un set di test di unita' per mezzo del plugin [Maven Surefire](https://maven.apache.org/surefire/maven-surefire-plugin/). `mvn test`:
* Questi tre jobs vengono lanciati in parallelo.
  * Esecuzione dei test automatici sul front-end con il framework [Jest](https://jestjs.io/). `npm run test`
  * Build del codice compilato e generazione del JAR eseguibile. `mvn package`
  * Esecuzione dei test end-to-end con il plugin [Cypress](https://www.cypress.io/); vengono testate le funzionalita' dell'applicazione 
    simulando l'interazione tra utente e interfaccia, come click di bottoni, inserimento di dati, ecc. `npm run e2e`
* Esecuzione dei test di integrazione e controllo dei risultati finalizzato ad assicurare il rispetto dei criteri di qualita'. `mvn verify`

# Rilascio del software

Dopo che i test sono stati superati e le modifiche integrate al sorgente, viene rilasciata una nuova [versione](https://github.com/estranged18/warehouse/releases) del software e pubblicato il pacchetto contenente il JAR nella sezione [packages](https://github.com/estranged18?tab=packages&repo_name=warehouse) di GitHub.
Questa operazione viene eseguita attivando manualmente un [workflow](https://github.com/estranged18/warehouse/blob/master/.github/workflows/release-and-publish-%5Bmaster%5D.yml) dedicato, che deve essere modificato preventivamente aggiungendo il corretto [numero di versione](https://semver.org/) e specificando nel body quali modifiche sono state apportate in questa versione.

![](https://https://imgur.com/R3lX8kk.png)
