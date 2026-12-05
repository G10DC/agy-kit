# Guida a UltraCode in Antigravity (`agy`)

UltraCode è la modalità di Antigravity a massima intensità: ragionamento profondo, esecuzione autonoma e un protocollo rigido contro le allucinazioni. Si ispira alla modalità *Ultracode* di Claude Code.

> **Regole:** l'unica fonte è la skill [`skills/ultracode/SKILL.md`](../skills/ultracode/SKILL.md), installata in `~/.gemini/config/skills/ultracode/`. Questa guida spiega come usarla e non ne ricopia il testo.

---

## 1. Componenti

| Componente | Ruolo |
|---|---|
| `ultracode` / `agy-ultracode` | Avvia `agy` con il modello principale, l'effort configurato (default `high`, omesso automaticamente per gli Orchestrator) e, se configurato, senza richieste di permesso |
| Skill `ultracode` | Contiene la divisione dei ruoli tra i modelli, la tassonomia a 5 livelli, le 6 Iron Rules, la sequenza Plan → Reproduce → Build → Verify, la revisione da 3 prospettive, il gate di verifica finale su `claude-opus-5-5-medium` (fallback `gemini-4-carbon-high` → `gemini-4-neon-high`) e la verifica deterministica |
| `/ultracode` | Comando che carica la skill. Lo script lo mette sempre in testa al prompt, perché in Antigravity le skill sono "on demand". Funziona in `-p`; in `-i` agy non espande il comando, quindi lì lo script aggiunge anche la richiesta esplicita di leggere `SKILL.md` (vedi sezione 3) |
| `~/.config/agy-kit/config` | Modello, effort e permessi (vedi il README) |

## 2. Ripartizione dei modelli

| Ruolo | Modello | Come viene imposto |
|---|---|---|
| Agente principale: architettura, sintesi, deduzioni, verifica pre-gate | `AGY_KIT_MODEL` (default `gemini-4-neon`) con `AGY_KIT_EFFORT` (default `high`, omesso per Orchestrator) | Flag della CLI, quindi in modo deterministico |
| Sotto-agenti (solo oltre ~40k token da leggere, >3 task paralleli o audit avversariale): `research` (sola lettura in sandbox) o `self` (operativo) | Flash (`Model: "flash"`, risolto lato server in `gemini-4-hydrogen-tiered-high`) | La skill prescrive `invoke_subagent` con modello `flash`. Il default del tool è `inherit`, cioè il modello principale |
| Verificatore finale indipendente (per deliverable sostanziali: codice/file, fix, architetture, compendi/report) | Claude Opus 5.5 Medium (`claude-opus-5-5-medium`) per deliverable Gemini; Gemini 4 Carbon High (`gemini-4-carbon-high`) per deliverable Claude; fallback `gemini-4-carbon-high` → `gemini-4-neon-high` | La skill prescrive `swarm` con `workspace: "inherit"` (sola lettura) sul modello cross-vendor, con switch in-place via `swarm(action="model")` in caso di 429; se tutti i candidati o `swarm` falliscono va segnalato `[VERIFICARE]` |
| Vietato | `flash_lite` | Regola della skill |

Il modello dei sotto-agenti e del verificatore viene scelto dall'agente principale seguendo la skill: `invoke_subagent` non espone un flag/parametro per ID modello arbitrari (usa solo tier come `flash` o `pro`), mentre `swarm` fissa `claude-opus-5-5-medium` (o `gemini-4-carbon-high` / `gemini-4-neon-high`) tramite il parametro `model`.

**Scegliere il modello e i profili rapidi (`-P` / `--profile`).** La skill non dipende dal nome del modello: il "motore di ragionamento" è quello configurato in `AGY_KIT_MODEL`. Il catalogo cambia lato server (verificato il 05/12/2026 su Pro/Ultra: `gemini-4-neon`, `gemini-4-carbon`, `gemini-4-hydrogen`, `gemini-pro-orchestrator-neon`, `gemini-pro-orchestrator`, `claude-opus-5-5`, `claude-sonnet-5-5`; i bucket di quota `Gemini Models` e `Claude and GPT models` sono separati). Con `--effort` (il default) l'ID va scritto **senza** il suffisso di sforzo (`gemini-4-neon`, `gemini-4-carbon`, `claude-opus-5-5`); per gli Orchestrator (`gemini-pro-orchestrator*`, budget fisso lato CLI) il kit omette `--effort` automaticamente. `xhigh` è disponibile solo su `gemini-4-neon` e `gemini-4-hydrogen`; `max` non è esposto su Pro/Ultra.

> **Orchestrator (`v1.5.14+`):** su Pro/Ultra la riga `Orchestrator` in `/model` permette di scegliere separatamente **Planner** (`Neon`, `Carbon`, `Claude Opus 5.5`), **Executor** (`Hydrogen`, `Neon`, `Claude Sonnet 5.5`) e i rispettivi effort (premendo `Tab`, default `high`). Da CLI, `--model gemini-pro-orchestrator*` usa quella configurazione salvata in `/model` (e `gemini-pro-orchestrator-argon` ripiega silenziosamente su `gemini-4-neon-high`): per forzare in modo deterministico Carbon o Opus da riga di comando usa `-P deep` / `-P claude` (o `--model gemini-4-carbon` / `claude-opus-5-5`).

| Profilo (`-P` / `--profile`) | Modello + Effort | Quando conviene usarlo |
|---|---|---|
| *(nessuno)* / `neon` | `gemini-4-neon` + `high` | Default quotidiano, compendi, analisi documentali e codice rigoroso (512K contesto in Antigravity) |
| `orch` | `gemini-pro-orchestrator-neon` (no `--effort`) | Feature multi-file, refactoring e cicli edit→test: hand-off Planner→Executor nello stesso turno senza overhead subagent |
| `deep` | `gemini-4-carbon` + `high` | Architetture complesse, SWE long-horizon, bug ostici, cybersecurity e audit profondi |
| `xhigh` | `gemini-4-neon` + `xhigh` | Massimo budget di ragionamento su Neon (Extra High) |
| `claude` | `claude-opus-5-5` + `medium` | Secondo bucket di quota (`Claude and GPT models`); il gate finale passa automaticamente a `gemini-4-carbon-high` |
| `fast` | `gemini-4-hydrogen` + `high` | Manutenzione leggera, test rapidi, script e risparmio quota Gemini |

Precedenza: `--model` / `--effort` espliciti prevalgono sempre su `--profile` / `-P`, che a sua volta prevale su variabili d'ambiente e file di config. In corso di sessione puoi comunque cambiare modello a caldo con `/model` (si applica dal turno successivo senza perdere il contesto). Se l'ID non si risolve, in `-p` agy fallisce, mentre in `-i` ripiega **in silenzio** su un modello di default. `agy-kit doctor` confronta `AGY_KIT_MODEL` con `agy models` (errore con l'elenco dei candidati se manca; solo un avviso se `agy models` non risponde); con `AGY_KIT_CHECK_MODEL=1` lo stesso controllo avvisa su stderr a ogni avvio in `-i` (spento di default: `agy models` interroga il server e aggiunge qualche secondo).

## 3. Uso

```bash
ultracode                                       # sessione interattiva
ultracode "risolvi il memory leak nel worker websocket"
ultracode -p "esegui un security audit sugli endpoint di autenticazione"   # non interattivo
echo "controlla i test rossi" | ultracode -p    # prompt letto da stdin
ultracode -c                                    # riprende l'ultima conversazione
ultracode -c "continua da dove eri rimasto"     # riprende E aggiunge subito un task
ultracode -P orch "refactor del modulo auth"    # profilo Orchestrator (Planner + Executor)
ultracode -P deep "audit race condition"        # profilo Gemini 4 Carbon High
ultracode -P claude "rivedi architettura"       # profilo Claude Opus 5.5 Medium (2° bucket)
ultracode --model gemini-4-hydrogen --effort low "task veloce"   # sostituisce profilo/config del kit
agy ultracode …                                 # stessa cosa, tramite la funzione di shell
```

`/ultracode` viene anteposto **sempre**, qualunque sia la forma con cui indichi il task, e non viene aggiunto due volte se il testo comincia già con `/ultracode`:

| Comando | Cosa riceve `agy` |
|---|---|
| `ultracode` (nessun argomento) | `-i '/ultracode …'` con la richiesta di lettura di `SKILL.md` (vedi sotto) e il messaggio « Sessione UltraCode attiva. Attendi il mio primo task. » |
| `ultracode "task"` | `-i '/ultracode …'` con la richiesta di lettura di `SKILL.md`, una riga vuota e il task |
| `ultracode -p "task"` | `-p '/ultracode task'` |
| `echo "task" \| ultracode -p` | `-p '/ultracode task'` (letto da stdin; con `--input-format stream-json` lo stdin resta ad `agy`, che lo legge da sé riga per riga, e il prefisso non si applica) |
| `ultracode -c` | `-c -i '/ultracode'` (nessuna richiesta di lettura e nessun messaggio: la skill è già nella conversazione ripresa; lo stesso con `--conversation <id>`) |
| `ultracode -c "task"` | `-c -i '/ultracode task'` |
| `ultracode -P deep "task"` | `--model gemini-4-carbon --effort high -i '/ultracode …'` + lettura di `SKILL.md` + task (`-P`/`--profile`: `neon\|orch\|deep\|xhigh\|claude\|fast`; sconosciuto o mancante → exit 2) |
| `ultracode --model M --effort E "task"` | `--model M --effort E -i '/ultracode …'` + lettura di `SKILL.md` + task (sostituiscono profilo e config del kit, senza duplicati) |
| `ultracode -p "task" altro-argomento` | **errore, exit 2**: il prompt è già indicato con `-p`; metti tutto il task in un solo argomento tra virgolette |
| `ultracode -- "-task che inizia per trattino"` | tutto ciò che segue `--` è testo del task, passato invariato |

**Caricamento della skill.** In `-p` basta il prefisso `/ultracode`, che agy espande (nei log dei run `-p` il blocco della skill c'era sempre). In `-i` agy **non** espande il comando nel prompt iniziale (osservato in 17 sessioni su 17): `ultracode` e `compendio` costruiscono perciò un prompt che comincia ancora con `/ultracode`, poi chiede di leggere per intero `SKILL.md` prima di ogni altra azione (percorso installato da `.install-paths`, altrimenti la copia nel kit) e di applicarne le regole, e solo dopo riporta il task. Con `-c`/`--conversation` la richiesta non viene aggiunta; se `SKILL.md` non si trova resta il solo prefisso. Per verificare, apri `ultracode` e guarda se la sessione apre `SKILL.md` come prima azione.

Un valore di `-p`/`-i` che inizia per `-` riceve comunque il prefisso (non viene scambiato per un flag), a meno che sia esattamente un altro flag noto di `agy` — in quel caso il prompt arriva dall'argomento successivo, oppure da stdin se non ce n'è uno.

## 4. Permessi e sandbox

- `ultracode` e `compendio` passano `--dangerously-skip-permissions` **solo** se `AGY_KIT_SKIP_PERMISSIONS` vale esattamente `1` (il default quando la variabile non è impostata affatto). Un valore vuoto o diverso da `1`, in ambiente o nel file di config, fa chiedere conferma dei comandi come di consueto: la regola è fail-closed, non fail-open.
- Le sessioni `agy` normali **chiedono i permessi** come di consueto. Per il vecchio comportamento, che salta i permessi ovunque, imposta `AGY_KIT_PLAIN_SKIP_PERMISSIONS=1`; non è consigliato. La variabile d'ambiente, se impostata anche a `0`, prevale sempre sul file di config.
- `AGY_KIT_SANDBOX=1` fa aggiungere `--sandbox` (restrizioni sul terminale imposte da `agy` stesso) dopo il flag dei permessi. Utile in aggiunta a `AGY_KIT_SKIP_PERMISSIONS=0` quando vuoi un confine più netto, per esempio con Compendio su documenti di terzi (vedi [GUIDA_COMPENDIO.md](GUIDA_COMPENDIO.md)).

## 5. Verifica dell'installazione

```bash
agy-kit doctor            # binario, comandi, skill, Python, shell (su Windows anche wrapper e shim .cmd)
agy-kit doctor --online   # in più: il modello risponde e la skill viene caricata (in -p)
```
