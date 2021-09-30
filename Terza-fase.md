La terza fase prevede la messa in produzione di Warehouse su ambiente cloud scalabile, e l'integrazione dello step di deployment automatico alla CI/CD pipeline di GitHub. <br />
In questo modo l'utente esterno potra' raggiungere l'applicazione in qualsiasi momento, attraverso uno specifico [URL](http://warehouse-dev.eba-kmvc9yxy.eu-west-1.elasticbeanstalk.com/) e avere sempre a disposizione l'ultima versione disponibile.

# Esecuzione di Warehouse su cloud AWS

Tramite il servizio AWS Elastic Beanstalk e' stato configurato il seguente ambiente di esecuzione:

*  Una macchina EC2 di tipo _T2.micro_ scalabile on demand fino a quattro istanze.
* Un database PostgreSQL istanziato tramite il servizio RDS, all'interno dell'ambiente stesso. Il database é in esecuzione su una macchina di tipo _t3.micro_.