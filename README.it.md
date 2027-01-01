# GiadaWare Engineering Workflow (GEW)

**Governed Agentic Software Engineering**

Versione: 0.1.0-draft

Stato: Metodologia candidata

[English](README.md)

**Come possiamo rendere lo sviluppo software assistito
dall'intelligenza artificiale disciplinato, controllabile,
verificabile e manutenibile, evitando il vibe coding incontrollato?**

GEW affronta questa sfida attraverso una metodologia ingegneristica
che integra gli agenti IA nel processo di sviluppo software,
preservando la responsabilità umana, la qualità delle specifiche,
la verifica indipendente e la manutenibilità del software nel tempo.

Inizia dalla [guida rapida a GEW](docs/quick-start.it.md) per
sperimentare il metodo su un piccolo progetto indipendente
e confrontare diversi approcci.

## Perché GEW?

Lo sviluppo software assistito dall'intelligenza artificiale
introduce capacità che possono accelerare il ragionamento,
l'implementazione, la verifica e il riutilizzo della conoscenza.

Queste capacità non eliminano la necessità dell'ingegneria
del software.

Rendono sempre più importanti le specifiche esplicite,
i confini di autorità, la verifica indipendente
e la responsabilità delle decisioni.

GEW formalizza un approccio ingegneristico sviluppato
attraverso la collaborazione concreta tra ingegneri
umani e agenti IA.

Il suo obiettivo non è massimizzare la quantità di codice
generato, ma produrre risultati ingegneristici coerenti
con le specifiche, verificabili e manutenibili.

## Che cos'è GEW?

GEW è una metodologia di ingegneria del software guidata
dalle specifiche, assistita da agenti IA e governata
da autorità esplicita, contratti operativi, verifica
indipendente e apprendimento controllato.

Distingue:

- conoscenza da autorità;
- capacità da autorizzazione;
- autonomia di ragionamento da permesso operativo;
- implementazione da verifica;
- verifica da accettazione;
- apprendimento candidato da conoscenza autorevole.

GEW non prescrive uno specifico fornitore IA, modello,
linguaggio di programmazione, ambiente di sviluppo
o motore di orchestrazione.

## Principi fondamentali

| ID | Principio |
| --- | --- |
| GEW-I001 | La capacità non è autorità. |
| GEW-I002 | L'output dell'IA è un dato, mai un'autorità. |
| GEW-I003 | Il contesto non è autorità. |
| GEW-I004 | La specifica precede l'implementazione sostanziale. |
| GEW-I005 | L'evidenza precede le dichiarazioni di completamento. |
| GEW-I006 | La verifica richiede un oracolo indipendente. |
| GEW-I007 | L'autonomia non implica autorizzazione. |
| GEW-I008 | Una verifica superata non implica validità universale. |
| GEW-I009 | L'apprendimento non implica la promozione automatica della conoscenza. |
| GEW-I010 | La conoscenza irrisolta rimane irrisolta. |

Consultare i [principi fondamentali](docs/methodology/principles.md)
per le motivazioni e le implicazioni.

## Critical Research Contract (CRC)

Prima della ricerca sostanziale, definire scopo, baseline, vantaggio
plausibile, falsificazione economica, condizioni di arresto e budget.
La sola qualificazione tecnica non dimostra l'utilità concreta.
Un risultato negativo supportato può giustificare l'arresto,
non il successo del prodotto.

Consultare il [Critical Research Contract](docs/methodology/critical-research-contract.md),
un'estensione metodologica candidata.

## Ciclo di vita ingegneristico

```mermaid
flowchart TD
    A[Obiettivo ingegneristico autorizzato] --> B[Navigazione della conoscenza]
    B --> C[Specifica e progettazione]
    C --> D[Implementazione circoscritta]
    D --> E[Verifica indipendente]
    E --> F{Verdetto del gate}
    F -->|PASS| G[Risultato verificato]
    F -->|FAIL| H[Preservare le evidenze e indagare]
    H --> I{Correzione autorizzata e fattibile?}
    I -->|Sì| D
    I -->|No| J[Arresto o escalation]
    F -->|Bloccato o inconcludente| J
    G --> K[Accettazione da parte dell'autorità competente]
    K --> L[Apprendimento governato]
```

Si tratta di un ciclo di vita concettuale, non di un
processo waterfall obbligatorio o di un'architettura
software già distribuita.

Le attività possono ritornare a fasi precedenti quando
nuove evidenze invalidano le ipotesi o rivelano
specifiche incomplete.

## Ruoli funzionali

GEW identifica otto responsabilità funzionali.

| Ruolo | Responsabilità |
| --- | --- |
| Human Authority | Stabilire le autorizzazioni e assumere le decisioni rilevanti |
| Supervisor | Coordinare attività ingegneristiche circoscritte |
| Knowledge Navigator | Individuare la conoscenza autorevole applicabile |
| Designer | Elaborare specifiche e proposte architetturali |
| Implementer | Eseguire modifiche autorizzate |
| Reviewer | Individuare difetti, rischi e incoerenze |
| Verifier | Valutare le affermazioni mediante oracoli indipendenti appropriati |
| Learning Curator | Preparare e qualificare conoscenza riutilizzabile candidata |

I ruoli non corrispondono necessariamente ad agenti
o processi software distinti.

Un meccanismo di orchestrazione può coordinare queste
responsabilità senza acquisire implicitamente autorità
decisionale.

Consultare l'[Agent Role Model](docs/methodology/agent-role-model.md)
e l'[Orchestration Boundary](docs/architecture/orchestration-boundary.md).

## Specifica della metodologia

| Documento | Argomento |
| --- | --- |
| [Overview](docs/methodology/overview.md) | Ambito, obiettivi e identità metodologica |
| [Principles](docs/methodology/principles.md) | Invarianti ingegneristici fondamentali |
| [Engineering lifecycle](docs/methodology/engineering-lifecycle.md) | Missioni, specifiche, esecuzione, gate e chiusura |
| [Critical Research Contract](docs/methodology/critical-research-contract.md) | Ammissione della ricerca, falsificazione, condizioni di arresto e budget |
| [Authority model](docs/methodology/authority-model.md) | Autorizzazione, delega, autonomia ed escalation |
| [Verification model](docs/methodology/verification-model.md) | Oracoli indipendenti, evidenze e correzione |
| [Learning model](docs/methodology/learning-model.md) | Qualificazione ed evoluzione controllata della conoscenza |
| [Agent role model](docs/methodology/agent-role-model.md) | Responsabilità funzionali e collaborazione |

La lingua primaria della specifica metodologica è l'inglese.

## L'ecosistema GiadaWare

GEW trae origine da diverse iniziative GiadaWare esistenti.

| Iniziativa | Contributo |
| --- | --- |
| Knowledge Navigation Architecture (KNA) | Navigazione contestuale della conoscenza e autorità |
| Personal Harness (PH) | Protocolli durevoli di collaborazione umano-agente |
| Agent Standards | Governance ingegneristica a livello di repository |
| [GiadaWare AI](https://github.com/gcomneno/giadaware-ai) | Capacità consultive IA tipizzate e validazione deterministica |
| [LeLe Manager](https://github.com/gcomneno/lele-manager) | Gestione canonica delle lezioni apprese e riutilizzo governato della conoscenza |

Queste iniziative presentano differenti livelli di maturità.

Alcune capacità sono implementate nel software.
Altre sono esercitate attraverso la collaborazione
interattiva oppure rimangono proposte architetturali
sperimentali.

GEW non sostiene che questi componenti costituiscano
una piattaforma automatizzata integrata.

Consultare la [Capability and Maturity Matrix](docs/architecture/capability-maturity-matrix.md).

## Orchestrazione agentica

GEW separa la governance metodologica dal meccanismo
utilizzato per coordinare i partecipanti alle attività
ingegneristiche.

Supervisione umana, collaborazione interattiva tra agenti,
procedure automatizzate mediante script e meccanismi
esterni di orchestrazione qualificati sono possibili
modalità di realizzazione.

Ornith-loop è un primo candidato esterno da approfondire.

La potenziale compatibilità e l'efficacia comparativa
rimangono da qualificare.

Non è stata assunta alcuna decisione di adozione.

GEW consente il ragionamento autonomo entro i confini
di una missione autorizzata.

Il self-scaffolding non implica auto-autorizzazione.

## Evidenze e riproducibilità

GEW distingue il supporto documentale, la riproduzione
comportamentale e la sperimentazione comparativa.

La valutazione documentale iniziale identifica supporto
per tutti e dieci i principi fondamentali candidati.

L'inventario delle sorgenti comprende diciannove artefatti,
otto dei quali sono risultati pubblicamente accessibili
senza autenticazione alle revisioni identificate.

Gli altri undici artefatti sono interni.

La completa riproducibilità documentale indipendente
non è pertanto ancora dimostrata.

Documenti pertinenti:

- [Tracciabilità dei principi](docs/governance/principle-traceability.md)
- [Valutazione documentale](docs/governance/principle-traceability-review.md)
- [Protocollo di riproducibilità](experiments/reproducibility-protocol.md)

## Caso di riferimento: Atelier Kit

Il caso di riferimento iniziale ricostruisce l'ingegnerizzazione
di un runtime Demo pubblico isolato per Atelier Kit.

Esamina la specificazione architetturale preventiva,
l'autorizzazione circoscritta, l'implementazione incrementale,
i checkpoint di verifica e l'accettazione operativa.

Il caso documenta pratiche ingegneristiche storiche
successivamente formalizzate in GEW.

Non dimostra un'attribuzione causale dei risultati a GEW,
la correttezza comportamentale attuale o la superiorità
comparativa.

Consultare il [caso di riferimento Atelier Kit](case-studies/atelier-kit/public-demo-runtime-isolation.md).

## Maturità attuale

| Ambito | Stato |
| --- | --- |
| Specifica metodologica | Bozza candidata |
| Principi fondamentali | Supporto documentale identificato |
| Modello unificato dei ruoli funzionali | Estensione candidata |
| Caso di riferimento storico | Ricostruzione documentale completata |
| Revisione indipendente esterna | Non eseguita |
| Riproduzione comportamentale | Non eseguita |
| Sperimentazione comparativa | Non eseguita |
| Orchestrazione agentica automatizzata | Non dimostrata |
| Piattaforma GEW automatizzata integrata | Non dimostrata |

GEW viene pubblicato per consentirne l'esame, la critica,
la riproduzione e l'ulteriore sviluppo.

Le sue affermazioni devono rimanere proporzionate
alle evidenze disponibili.

## Contribuire

Sono benvenuti critiche costruttive, controesempi,
repliche indipendenti e approcci ingegneristici alternativi.

I contributi devono distinguere osservazioni, ipotesi,
proposte candidate e risultati dimostrati.

Consultare [CONTRIBUTING.md](CONTRIBUTING.md).

## Licenza

La documentazione metodologica è destinata alla distribuzione
secondo la licenza Creative Commons Attribution 4.0
International.

Consultare [LICENSE](LICENSE).

I progetti esterni e gli artefatti citati conservano
le rispettive licenze.

---

Usare l'IA non significa rinunciare all'ingegneria del software.

Significa ripensare come praticarla rigorosamente
in presenza di nuove capacità.
