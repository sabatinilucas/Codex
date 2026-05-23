# Codex: Data Governance, Machine Learning & Database Architecture

Benvenuto in **Codex**. Questo repository centralizza la mia attività di ricerca applicata, progettazione concettuale e ingegnerizzazione del dato. Include framework per la modellazione di basi dati complesse, pipeline di orchestrazione ETL/ELT, protocolli di conformità normativa (*Privacy by Design*) e implementazioni avanzate di intelligenza artificiale applicate alla Pubblica Amministrazione e all'Healthcare.

---

## 🛠️ Architettura del Software & Data Engineering Focus

Il progetto è strutturato per riflettere l'intero ciclo di vita del dato, garantendo scalabilità, integrità referenziale e sicurezza in contesti ad alta dimensionalità.

### 1. Database Design & Relational Modeling (`/database`)
Questa sezione dimostra la scomposizione concettuale e logica di domini complessi (ispirata alla gestione di ecosistemi urbani e flussi informativi interregionali eterogenei).
* **Modellazione Relazionale:** Schemi DDL SQL ottimizzati per PostgreSQL/MySQL, completi di vincoli di integrità referenziale, chiavi primarie/esterne e indici speculativi per l'ottimizzazione delle performance di query complesse.
* **Database Normalization:** Strutturazione dei dati in Terza Forma Normale (3NF) per l'eliminazione della ridondanza e la prevenzione delle anomalie di inserimento/aggiornamento, bilanciata con strategie di denormalizzazione mirata per cruscotti analitici e data warehouse.

### 2. Data Engineering & Ingestion Pipelines (`/pipelines`)
Framework di orchestrazione scritti in Python per il trattamento del "dato sporco" proveniente da sorgenti non standardizzate (IoT, API transazionali, flussi demografici e flat files).
* **ETL/ELT Robusti:** Sviluppo di moduli riutilizzabili in Pandas e NumPy per il parsing, la validazione dei tipi di dato, il type-casting rigoroso e la gestione computazionale dei valori mancanti (*Data Imputation*).
* **Data Fusion:** Algoritmi di standardizzazione e fusione algoritmica di record strutturati e non strutturati per garantire l'interoperabilità tra sistemi informativi diversi.

### 3. Privacy-Preserving Data Science (`/privacy-compliance`)
Implementazione pratica dei framework normativi (GDPR) applicata a moli di dati sensibili prima dei processi di addestramento dei modelli o di business intelligence.
* **Data Masking & Pseudonimizzazione:** Algoritmi di mascheramento dinamico e hashing crittografico per la protezione dell'identità dei record sensibili (es. record sanitari o dati anagrafici cittadini).
* **Privacy by Design:** Tecniche di partizionamento sicuro dei dati per consentire l'estrazione di feature analitiche e statistiche aggregate senza violare i vincoli di riservatezza.

### 4. Advanced Analytics & Machine Learning (`/models`)
Soluzioni algoritmiche predittive, modelli inferenziali e tecniche di ottimizzazione stocastica avanzata.
* **Modellazione Predittiva:** Implementazione di pipeline di Machine Learning (Scikit-Learn, Deep Learning) per il monitoraggio dei flussi territoriali e l'allocazione predittiva delle risorse (es. saturazione slot orari e liste d'attesa).
* **Large Language Models (LLM) & RAG:** Script dedicati all'orchestrazione locale di modelli linguistici open-source (tramite LangChain/Ollama) per il querying semantico di documentazione amministrativa e l'interazione intelligente.

---

## 💻 Tech Stack & Frameworks
* **Languages:** Python (Pandas, NumPy, Scikit-Learn, SciPy), SQL
* **Data Storage & Design:** PostgreSQL, MySQL, Data Warehouse Architectures, ERD (Entity-Relationship Diagrams)
* **Business Intelligence:** PowerBI, Tableau integration pipelines
* **Environments & Tools:** Google Colab, Jupyter Notebooks, Git workflows, Local LLM deployment (Ollama/Hugging Face)

---

## 👥 Contatti e Attività Didattica
Le architetture e i casi di studio standardizzati all'interno di questo repository vengono integrati attivamente come materiale laboratoriale e didattico all'interno dei corsi universitari (LM Digital Humanities, LM Valorizzazione dei Territori e Turismi Sostenibili) presso l'**Università degli Studi di Genova**, consentendo agli studenti di confrontarsi direttamente con le problematiche computazionali e ingegneristiche del mondo reale.

* **Email Istituzionale:** luca.sabatini@unige.it
