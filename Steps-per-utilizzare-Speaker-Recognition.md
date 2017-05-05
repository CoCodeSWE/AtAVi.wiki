Le API Reference di questo servizio esterno non sono il massimo visto che non forniscono ne un tutorial ne un minimo step by step. In ogni caso son riuscito a trovare il procedimento per: i) creare un profilo ii) farne l'enrollment iii) tentare il login.

Il procedimento in realtà non è complesso.

### Creare il profilo
Contattare l'endpoint scritto in questa pagina, in maniera tale da ottenere il `verificationProfileId` https://westus.dev.cognitive.microsoft.com/docs/services/563309b6778daf02acc0a508/operations/563309b7778daf06340c9652 

### Fare enrollment
Contattare l'endpoint scritto in questa pagina utilizzando il`verificationProfileId` appena ottenuto. https://westus.dev.cognitive.microsoft.com/docs/services/563309b6778daf02acc0a508/operations/56406930e597ed20c8d8549c.
Per arrivare nello stato di Enrolled, contattare questo endpoint per 3 volte.

### Tentare il login 
Facile, https://westus.dev.cognitive.microsoft.com/docs/services/563309b6778daf02acc0a508/operations/56406930e597ed20c8d8549d