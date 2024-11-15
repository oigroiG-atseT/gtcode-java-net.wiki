# Introduzione
Le `Response` rappresentano le possibili risposte previste dalla libreria durante la comunicazione tra i server.<br>
Ognuno di questi oggetti espone dei metodi di utility volti a semplificare la valorizzazione delle risposte:

#### asSuccess()
Il metodo `asSuccess()`, ed i relativi overload, indicano che la risposta deve rappresentare un esito positivo.

#### asError()
Il metodo `asError()`, ed i relativi overload, indicano che la risposta deve rappresentare un esito negativo.

> [!NOTE]
> Un oggetto di risposta ha come stato di default `BasicStatus.UNKNOWN`.

# GenericResponse
Rappresenta una risposta generica contenente uno stato (`status`) e un messaggio (`message`).

**Esempio**
``` java
@DeleteMapping("/deleteFile/{fileId}")
@ResponseBody
public GenericResponse delete(@PathVariable("fileId") int id) {
    var response = new GenericResponse();
    try {
        fileService.delete(id);
        response.asSuccess("File eliminato con successo");
    } catch (Exception e) {
        response.asError(e.getMessage())
    }
    return response;
}
```

# SingleResponse
Rappresenta una risposta contenente un elemento.

**Esempio**
``` java
@GetMapping("/getFileMetadata/{fileId}")
@ResponseBody
public SingleResponse getMetadata(@PathVariable("fileId") int id) {
    var response = new SingleResponse<Metadata>();
    try {
        Metadata metadata = fileService.getMetadataByFileId(id);
        response.asSuccessfull(metadata);
    } catch (Exception e) {
        response.asError(e.getMessage())
    }
    return response;
}
```

> [!NOTE]
> In SingleResponse il metodo per valorizzare il contenuto e lo stato è chiamato in maniera differente poiché, in caso contrario, questo entrerebbe in conflitto con il metodo `asSuccess(String message)` nel caso il tipo dichiarato venga settato a `String`.

# ListResponse
Rappresenta una risposta contenente una lista di elementi.

**Esempio**
``` java
@GetMapping("/getFileVersions/{fileId}")
@ResponseBody
public ListResponse<String> getVersions(@PathVariable("fileId") int id) {
    var response = new ListResponse<String>();
    try {
        List<String> versions = fileService.getVersionsByFileId(id);
        response.asSuccess(versions);
    } catch (Exception e) {
        response.asError(e.getMessage())
    }
    return response;
}
```

# PaginatedResponse
Rappresenta una risposta contenente una lista di elementi ottenuti da una richiesta paginata.

**Esempio**
``` java
@GetMapping("/getFilesByUserId/{userId}/{offset}/{limit}")
@ResponseBody
public PaginatedResponse<FileRecord> getFilesByUserId(@PathVariable("userId") int id, @PathVariable int offset, @PathVariable int limit) {
    var response = new ListResponse<FileRecord>();
    try {
        List<FileRecord> files = fileService.getFiles(id, offset, limit);
        int totalCount = fileService.getFile(id, 0, Integer.MAX_VALUE).size();
        response.asSuccess(files, totalCount);
    } catch (Exception e) {
        response.asError(e.getMessage())
    }
    return response;
}
```