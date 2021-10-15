# Infrastructure as code

Nella sezione precedente é stato generato un environment completo per il deploy di Warehouse su cloud AWS, tramite il servizio Elastic Beanstalk.

Il compito di costruire i vari componenti dell'infrastruttura e collegarli tra loro é interamente delegato al servizio, mentre l'utente é limitato ad interagire con la GUI e non può vedere lo strato sottostante.

Il processo di [Infrastructure as Code (IaC)](https://en.m.wikipedia.org/wiki/Infrastructure_as_code) risponde all'esigenza di avere l'infrastruttura hardware sotto il controllo dello sviluppatore, quindi sotto forma di codice sorgente versionabile e distribuibile.

In questa fase é stato ricreato attraverso il software IaC [Terraform](https://www.terraform.io/) di _HashiCorp_, l'ambiente precedentemente generato con Elastic Beanstalk, . Il codice dell'infrastruttura é consultabile nella resooitory [terraform-warehouse](https://github.com/estranged18/terraform-warehouse).




