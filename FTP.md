> [!NOTE]
> Questa è solo una documentazione introduttiva, per ulteriori informazioni consultare il javadoc.

# Introduzione
Il package `FTP` mette a disposizione classi per la comunicazione tramite il protocollo FTP.

# FTPSessionFactory
Le classi che implementano questa interfaccia contengono metodi per la creazione di oggetti `FTPSession`.<br>
L'implementazione di base è `FTPSessionFactoryApache` la quale utilizza l'`FTPClient` di apache-commons-net.
L'interfaccia espone metodi per la creazione di sessioni utilizzando una configurazione fornita al momento della 
creazione dell'istanza o all'invocazione del metodo `openSession()`. 

##### Esempio
```java
    FTPSessionFactory factory = new FTPSessionFactoryApache(configuration);

    @Cleanup FTPSession session = factory.openSession(); //CREA UNA SESSIONE CON "configuration"

    @Cleanup FTPSession session2 = factory.openSession(configuration2); //CREA UNA SESSIONE CON "configuration2"
```
# FTPConfiguration
Questa classe contiene i parametri per creare una sessione FTP verso un dato server.<br>
Valorizzando l'attributo `directory` viene indicato di connettersi a quella directory specifica al posto della root configurata nel server.

```java
    @Bean
    public FTPConfiguration ftpConfiguration() {
        var configuration = new FTPConfiguration();
        configuration.setServer("127.0.0.1");
        configuration.setDirectory(Path.of("/specific-directory"));
        configuration.setPort(21);
        configuration.setUsername("username");
        configuration.setPassword("password");
        return configuration;
    }
```

# FTPSession
Le classi che implementano questa interfaccia contengono metodi per interagire con un server FTP e sono:<br>
* `download`
* `upload`
* `delete`
* `execute`

### Download
Questo metodo permette di scaricare una data risorsa dal server associato alla sessione in uso.

#### Esempio

```java
    @Cleanup var session = factory.openSession();

    FTPStreamResponse response = session.download(Path.of("remote-directory/file.txt"));
```

> [!WARNING]
> Prima di chiudere la sessione è necessario chiudere lo stream restituito.
    
### Upload
Questo metodo, e i relativi overload, permettono di caricare un file nel server FTP associato alla sessione in uso.

#### Esempio
```java
    @Cleanup var session = factory.openSession();

    //CARICA IL FILE "file.txt" NELLA DIRECTORY SPECIFICATA ALLA CREAZIONE DELLA SESSIONE 
    FTPResponse response = session.upload(Path.of("local-directory/file.txt"));
    //CARICA IL FILE "file.txt" NELLA DIRECTORY FORNITA, CREANDOLA SE NON ESISTE
    FTPResponse response = session.upload(Path.of("local-directory/file.txt"), Path.of("remote-directory/new-remote-directory"));
```

### Delete
Questo metodo permette di eliminare una risorsa dal server associato alla sessione in uso.

#### Esempio
```java
    @Cleanup var session = factory.openSession();
 
    FTPResponse response = session.delete(Path.of("remote-directory/file.txt"));
```

### Execute
Questo metodo permette di eseguire un comando nel file-system del server associato alla sessione in uso.
 
#### Esempio
```java
    @Cleanup var session = factory.openSession();

    FTPResponse response = session.execute("chmod 777 remote-directory/file.txt");
```
# FTPResponse
`FTPResponse` e `FTPStreamResponse` sono gli oggetti restituiti dai vari metodi utilizzabili per interagire con il server FTP.

### FTPResponse
Rappresenta la risposta a un comando che non restituisce alcuna tipologia di dato; contiene lo stato (status) della richiesta,
un eventuale messaggio (message), il codice di risposta dal server (replyCode) e l'eventuale eccezione riscontrata (exception).

#### Esempio

```java
    @Cleanup var session = factory.openSession();

    FTPResponse response = session.execute("chmod abc remote-directory/file.txt");
    
    if (response.getStatus().equals(Status.ERROR)) {
        log.error(response.getMessage());
        throw response.getException();
    }
```

### FTPStreamResponse
Rappresenta la risposta a una richiesta di `downlaod`; oltre alle funzionalità di `FTPResponse` mette a disposizione 
metodi per la consumazione dello stream relativo alla risorsa richiesta.

#### Esempio

```java
    @Cleanup var session = factory.openSession();

    FTPStreamResponse response = session.download(Path.of("remote-directory/file.txt"));
    
    //METODO getStream()
    try {
        response.getStream().ifPresent(stream -> {
        //CONSUMAZIONE DELLO STREAM
        });   
    } finally {
        response.close();    
    }
    
    //METODO consume(), CHIUDE AUTONOMAMENTE LA RESPONSE
    response.consume(stream -> {
       //CONSUMAZIONE DELLO STREAM 
    });
```
# FTPReplyCode
Questa enum mappa tutti i codici di risposta previsti nel protocollo FTP e il loro relativo stato.

#### Esempio

```java
    var reply = FTPReplyCode.valueOfCode(553);
    assertThat(reply).isEqualTo(FTPReplyCode.FILE_NAME_NOT_ALLOWED);
    assertThat(reply.getStatus()).isEqualTo(FTPReplyCode.Status.NEGATIVE_PERMANENT);
```