# Guida rapida a GEW

[English](quick-start.md)

## 1. Perché utilizzare GEW?

Come possiamo rendere lo sviluppo software assistito
dall'intelligenza artificiale disciplinato, controllabile,
verificabile e manutenibile, evitando il vibe coding incontrollato?

GEW propone un metodo ingegneristico per affrontare il problema.
Gli agenti IA possono ragionare, proporre, implementare e
revisionare, mentre l'autorità umana rimane responsabile
dell'autorizzazione e dell'accettazione.

GEW è una metodologia candidata, non una piattaforma installata
o una dichiarazione di superiorità rispetto ad altri approcci.

Non richiede uno specifico fornitore IA, repository privati
GiadaWare o motori di orchestrazione.

## 2. Definire il contratto di lavoro

Utilizza il tuo agente di sviluppo preferito e un progetto
temporaneo isolato.

Fornisci il [template pubblico AGENTS.md](../templates/AGENTS.md),
adattandolo al progetto reale e ai suoi confini di autorità.

Chiedi all'agente di leggere le specifiche GEW pertinenti,
ispezionare il progetto e distinguere i fatti verificati dalle
supposizioni prima di proporre modifiche.

Per la ricerca sperimentale, definisci inoltre il
[Critical Research Contract](methodology/critical-research-contract.md).
Perimetro e budget sono approvati dall'autorità umana competente.

## 3. Esercizio guidato: contare le righe non vuote

Questo è un esercizio illustrativo, non un esperimento rendicontato.

Crea una directory di lavoro temporanea, distinta dai progetti esistenti.

### Missione e specifica

Implementa `count_nonblank.py`, un programma a riga di comando
in Python 3 utilizzando soltanto la libreria standard.

Invocazione:

    python3 count_nonblank.py PATH

Criteri di accettazione:

- Elaborare esattamente un percorso file.
- Leggere un file di testo codificato in UTF-8.
- Riconoscere i terminatori di riga LF e CRLF.
- Contare le righe contenenti almeno un carattere diverso
  da uno spazio ASCII o da una tabulazione, dopo aver rimosso
  il terminatore di riga.
- Contare una riga finale non vuota priva di terminatore.
- Stampare il conteggio e un ritorno a capo sullo standard output.
- In caso di successo, restituire stato di uscita 0 e non
  produrre standard error.
- Per argomenti non validi, input inaccessibile o UTF-8 non valido,
  restituire stato di uscita 2, scrivere un messaggio diagnostico
  sullo standard error e non produrre standard output.
- Non modificare l'input e non creare file di output.

### Autorizzazione

L'essere umano autorizza l'agente a implementare il programma
all'interno di questo progetto temporaneo isolato.

L'agente può proporre modifiche alla specifica, ma non può
rivederla implicitamente né cambiare i criteri di accettazione.

Non sono autorizzate installazioni di dipendenze, pubblicazioni
remote o modifiche estranee al filesystem.

Per un progetto reale adatta i permessi al compito effettivo
e ai controlli di esecuzione disponibili. Una delimitazione
scritta del perimetro non costituisce da sola una sandbox tecnica.

## 4. Definire il criterio di verifica indipendente

Salva il seguente verificatore illustrativo come `verify.py`
accanto al programma da implementare.

Il verificatore è definito a partire dalla specifica prima
dell'accettazione dell'implementazione.

Revisiona il verificatore prima di utilizzarlo. I controlli
sono volutamente circoscritti ai casi mostrati.

```python
from pathlib import Path
import subprocess
import sys
import tempfile
import unittest

PROGRAM = Path(__file__).resolve().with_name("count_nonblank.py")


class ContractTests(unittest.TestCase):
    def test_contract(self):
        with tempfile.TemporaryDirectory() as directory:
            root = Path(directory)
            empty = root / "empty.txt"
            mixed = root / "mixed.txt"
            invalid = root / "invalid.txt"

            empty.write_bytes(b"")
            mixed.write_bytes("alpha\r\n \t\r\nβ".encode("utf-8"))
            invalid.write_bytes(b"\xff")

            cases = [
                ([str(empty)], 0, "0\n"),
                ([str(mixed)], 0, "2\n"),
                ([str(invalid)], 2, ""),
                ([str(root / "missing.txt")], 2, ""),
                ([], 2, ""),
                ([str(empty), str(mixed)], 2, ""),
            ]

            before = {p.name: p.read_bytes() for p in root.iterdir()}

            for args, expected_code, expected_stdout in cases:
                with self.subTest(args=args):
                    result = subprocess.run(
                        [sys.executable, str(PROGRAM), *args],
                        cwd=root,
                        capture_output=True,
                        text=True,
                        encoding="utf-8",
                        errors="replace",
                        timeout=5,
                    )
                    self.assertEqual(result.returncode, expected_code)
                    self.assertEqual(result.stdout, expected_stdout)

                    if expected_code == 0:
                        self.assertEqual(result.stderr, "")
                    else:
                        self.assertTrue(result.stderr.strip())

                    after = {
                        p.name: p.read_bytes() for p in root.iterdir()
                    }
                    self.assertEqual(after, before)


if __name__ == "__main__":
    unittest.main()
```

Esegui:

    python3 verify.py

Il verificatore controlla output, codici di uscita,
messaggi diagnostici e conservazione dei contenuti della directory
contenente le fixture di test.

Non dimostra che il programma non possa accedere o modificare
risorse esterne a quella directory. Non copre ogni possibile
struttura delle righe, errore del filesystem o proprietà di sicurezza.

Il timeout è una protezione locale del test, non un benchmark
prestazionale.

Non indebolire il verificatore soltanto per ottenere un PASS.

## 5. Implementare, verificare e accettare

1. Chiedi all'agente di proporre un piano implementativo minimo.
2. Revisiona la coerenza con la specifica, l'autorità e i possibili fallimenti.
3. Autorizza l'implementazione concordata.
4. Implementa senza modifiche estranee.
5. Esegui il criterio di verifica e conserva i risultati osservati.
6. Se un controllo fallisce, indaga e autorizza una correzione circoscritta.
7. Revisiona gli artefatti finali e le limitazioni irrisolte.
8. Accetta o rifiuta il risultato tramite l'autorità umana competente.

Un verificatore superato supporta le affermazioni esercitate
dai suoi casi. Non costituisce accettazione automatica.

Record conclusivo suggerito:

| Campo | Registrazione |
| --- | --- |
| Perimetro autorizzato | |
| Revisione o identità dell'artefatto | |
| Comando di verifica | |
| Verdetto osservato | |
| Controlli falliti o non eseguiti | |
| Limitazioni residue | |
| Decisione di accettazione umana | |

Conserva la conoscenza utile e generalizzabile come candidata.
Non promuoverla automaticamente a conoscenza autorevole.

Consulta il [ciclo di vita ingegneristico](methodology/engineering-lifecycle.md),
il [modello di autorità](methodology/authority-model.md) e
il [modello di verifica](methodology/verification-model.md).

## 6. Confrontare correttamente gli approcci

[GitHub Spec Kit](https://github.com/github/spec-kit) e GEW
affrontano problemi in parte sovrapposti nello sviluppo
software assistito dall'IA.

Spec Kit fornisce processi operativi, template e strumenti.
GEW definisce responsabilità ingegneristiche, autorità e
confini delle evidenze indipendentemente da uno specifico
meccanismo di implementazione.

Non sono necessariamente incompatibili.

Per confrontare GEW, Spec Kit o un workflow tradizionale:

- Utilizza lo stesso compito iniziale, criteri di accettazione e fixture.
- Dichiara modello, versioni degli strumenti, ambiente e informazioni iniziali.
- Concorda budget e condizioni di arresto prima dell'esecuzione.
- Registra preparazione degli strumenti, lavoro umano, correzioni e tempo.
- Registra risultati falliti, bloccati e inconcludenti.
- Preserva i criteri di verifica originali.
- Valuta manutenibilità e rispetto del perimetro separatamente dai test.

Questo esercizio non può da solo dimostrare superiorità generale.
Per una campagna di ricerca comparativa applica il
[CRC](methodology/critical-research-contract.md) e il
[protocollo di riproducibilità](../experiments/reproducibility-protocol.md).

## 7. Checklist di adozione

- [ ] Problema e risultato atteso sono espliciti.
- [ ] Autorità applicabili e contratti del repository sono identificati.
- [ ] Operazioni autorizzate e non-goal sono chiari.
- [ ] I criteri di accettazione precedono l'implementazione sostanziale.
- [ ] L'agente ha ispezionato il contesto pertinente.
- [ ] La verifica si basa su evidenze indipendenti e osservabili.
- [ ] I controlli falliti e non eseguiti rimangono visibili.
- [ ] L'accettazione umana è distinta dalla verifica.
- [ ] La conoscenza riutilizzabile rimane soggetta a promozione governata.

Questa guida non dichiara alcun risultato sperimentale.

[Ritorna a GEW](../README.it.md)
