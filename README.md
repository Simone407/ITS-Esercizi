# Contesto e Riepilogo: Esame Finale ITS Academy (FullStack Developer)

## 1. Situazione Normativa e Obiettivo Personale
* **Titolo di studio:** Diploma di Tecnico Superiore (V livello EQF), ottenuto tramite percorso biennale ITS Academy (4 semestri, min. 1.800 ore).
* **Regole esame finale (D.M. 88/2023):** Per superare l'esame finale non basta il totale di 60/100, ma servono punteggi minimi in tutte e 3 le prove:
  1. **Prova scritta:** minimo 18/30 (30 domande).
  2. **Prova teorico-pratica:** minimo 24/40 (progetto backend Java/Spring + domande SQL).
  3. **Prova orale:** minimo 18/30 (discussione project work e stage).
* **Piano B (se l'esame non viene superato):**
  * Rimane valido il diploma di scuola superiore (IV livello EQF).
  * Si richiede alla segreteria ITS la **Certificazione delle competenze acquisite** (ai sensi dell'art. 5, comma 9 del D.M. 88/2023), documento ufficiale utile per il CV e per farsi riconoscere CFU in un'eventuale **università telematica** (es. Mercatorum, Pegaso, Unitelma, Uninettuno, eCampus).
* **Obiettivo attuale:** Dare tutto per superare l'esame al primo colpo e blindare almeno il **24/40** nella prova pratica, nonostante negli ultimi mesi di stage/lavoro non sia stato usato backend Java.

---

## 2. Ambiente d'Esame e Vincoli
* **PC:** Gli stessi usati durante i due anni di corso (IDE disponibili: **Eclipse** o **VS Code**).
* **Connessione:** **Assente (no internet)** durante la prova (quindi niente dipendenze da scaricare al volo, si usano progetti già configurati sul PC).
* **Livello di partenza:** Spiegazioni pratiche, dirette e passo-passo ("come a un principiante assoluto di Java/Spring").
* **Nota sul corso:** Ignorare completamente la parte "Cloud / Spring Data JPA / Postgres / query native" presente nella traccia (riguarda un altro corso). L'esame riguarda solo la versione **FullStack con DAO e Mappe in memoria**.
* **Parte SQL:** Le domande SQL saranno collegate allo stesso dominio dell'esercizio Java (dal modello concettuale/logico alle tabelle fino alle query).

---

## 3. Traccia di Riferimento: Progetto `SpringSpedizioni`
* **Package principale:** `com.spring.spedizioni`
* **Package richiesti:** `controller`, `service`, `dao`, `entity`, `dto`, `Mapper`
* **Dominio:**
  * `Destinazione`: `id` (int), `denominazione` (String). Pre-popolare 3 destinazioni con ID noti: `1 Roma`, `2 Firenze`, `3 Bologna`.
  * `Spedizione`: `id` (int, autogenerato), `destinazione` (riferimento a Destinazione), `stato` (`APERTA` o `CHIUSA`), lista di `Collo` (0 o più).
  * `Collo`: `id` (int, autogenerato), `descrizione` (String), `peso` in grammi (intero positivo).

### Endpoint REST richiesti (6 funzionalità)
1. **Aprire una spedizione:** `POST /spedizioni`
   * Riceve `idDestinazione`, crea una spedizione `APERTA` e vuota, genera l'ID e la restituisce. Errore **404** se `idDestinazione` non esiste.
2. **Aggiungere un collo:** `POST /spedizioni/{id}/colli`
   * Riceve `descrizione` e `peso`. Genera ID collo, lo aggiunge alla spedizione e restituisce la spedizione completa di tutti i colli.
   * Errori: **404** se `id` spedizione non esiste; **400** se `peso  = new ArrayList<>()`).

### Step 2: DAO con Mappe (`com.spring.spedizioni.dao`)
* `DAODestinazioni` (`@Repository`): `Map<Integer, Destinazione>` inizializzata nel costruttore con `1 -> Roma`, `2 -> Firenze`, `3 -> Bologna`. Metodo `findById(int id)`.
* `DAOSpedizioni` (`@Repository`): `Map<Integer, Spedizione>` + due contatori `int contatoreSpedizioni = 1` e `int contatoreColli = 1`. Metodi `save(Spedizione)`, `prossimoIdCollo()`, `findById(int)`, `findAll()`, `delete(int)`.

### Step 3: Eccezioni e Handler (`@RestControllerAdvice`)
* Create 3 eccezioni custom (`NotFoundException`, `BadRequestException`, `ConflictException`) che estendono `RuntimeException`.
* Creata classe `GlobalExceptionHandler` annotata con `@RestControllerAdvice` e metodi `@ExceptionHandler` che restituiscono `ResponseEntity.status(404 / 400 / 409).body(ex.getMessage())`.

### Step 4: Schema SQL collegato al dominio
* `destinazioni` (`id` PK, `denominazione`)
* `spedizioni` (`id` PK, `stato`, `id_destinazione` FK -> `destinazioni.id`)
* `colli` (`id` PK, `descrizione`, `peso`, `id_spedizione` FK -> `spedizioni.id`)

---

## 5. Prossimo Passo da Completare
Scrivere e spiegare in modo semplice e step-by-step:
1. I **DTO** (`com.spring.spedizioni.dto`) e il **Mapper** (`com.spring.spedizioni.Mapper`).
2. Il **Service** (`com.spring.spedizioni.service`) con tutta la logica e i controlli per lanciare le eccezioni 404/400/409.
3. Il **Controller** (`com.spring.spedizioni.controller`) con i 6 endpoint REST.
4. Esempi pratici di **query SQL** sulle 3 tabelle (`destinazioni`, `spedizioni`, `colli`) per prepararsi alle domande teoriche/pratiche.
