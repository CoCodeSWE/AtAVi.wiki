Le API Reference di questo servizio esterno non sono il massimo visto che non forniscono ne un tutorial ne un minimo step by step. In ogni caso son riuscito a trovare il procedimento per: i) creare un profilo ii) farne l'enrollment iii) tentare il login.

Il procedimento in realtà non è complesso.

**Attenzione**: il file audio da mandare nel corpo della richiesta HTTP dovrà essere di un certo formato. Al seguente link si trovano tutte le informazioni a riguardo: https://github.com/CoCodeSWE/AtAVi/wiki/File-Audio (visitato in data 2017-05-05) 

### Creare il profilo
È necessario prima di tutto creare il proprio profilo al quale associare gli enrollment.
Contattare l'endpoint descritto in questa pagina, in maniera tale da ottenere il `verificationProfileId` https://westus.dev.cognitive.microsoft.com/docs/services/563309b6778daf02acc0a508/operations/563309b7778daf06340c9652 (visitato in data 2017-05-05)

### Fare enrollment
Si può passare ora, facendo enrollment, alla creazione della propria impronta vocale.
Contattare l'endpoint descritto in questa pagina utilizzando il`verificationProfileId` appena ottenuto. https://westus.dev.cognitive.microsoft.com/docs/services/563309b6778daf02acc0a508/operations/56406930e597ed20c8d8549c (visitato in data 2017-05-05).
Per arrivare nello stato di Enrolled, contattare questo endpoint per 3 volte.

### Tentare il login 
A questo punto, si può tentare il login contattando l'endpoint descritto in questa pagina: https://westus.dev.cognitive.microsoft.com/docs/services/563309b6778daf02acc0a508/operations/56406930e597ed20c8d8549d (visitato in data 2017-05-05).