<p align="center">
<img width="140" height="140" alt="8896bb5c-773b-4d0f-b822-148453d6ea75" src="https://github.com/user-attachments/assets/3ae3fd9c-b198-4328-9cb1-baf25a745cf1" />
  &nbsp;&nbsp;
 <img width="140" height="140" alt="a152bcef-7a80-4bff-80c7-f1ad7bdb6295" src="https://github.com/user-attachments/assets/25dd2a42-f70b-4f1f-9967-ed353e8825ae" />

</p>

<h1 align="center">Νους</h1>

<p align="center">
  Γλώσσα προγραμματισμού στα ελληνικά, φτιαγμένη για AI.<br>
  <a href="#english">English below</a>
</p>

<p align="center">
  <a href="../../releases/latest"><b>⬇ Κατέβασε τη Νους</b></a>
</p>

---

## Τι είναι

Η **Νους** είναι γλώσσα προγραμματισμού φτιαγμένη για AI, σε **δύο εκδόσεις: με ελληνικές εντολές και με αγγλικές εντολές**. Με την ελληνική φτιάχνεις προγράμματα, εφαρμογές και AI χωρίς να ξέρεις αγγλικά.

- **Νους:** προγράμματα, παιχνίδια, εφαρμογές, πράκτορες AI, skills και plugins, σύνδεση με μοντέλα όπως το Claude και τα τοπικά μοντέλα του Ollama
- **Νους 2:** φτιάχνεις και εκπαιδεύεις **δικά σου γλωσσικά μοντέλα από το μηδέν**, με την αρχιτεκτονική των μεγάλων ανοιχτών μοντέλων (RMSNorm, RoPE, SwiGLU, GQA, Mixture of Experts), σε κάρτα γραφικών NVIDIA, AMD, Intel, Apple ή στον επεξεργαστή. Τα βγάζεις σε GGUF για το Ollama.

Ένα πρόγραμμα είναι Νους 2 όταν η πρώτη του γραμμή γράφει `νους 2`. Όλα τα προγράμματα της Νους 1 τρέχουν όπως πριν.

## Δείγμα

**Νους:**

```
μοντέλο Παραμυθάς:
    tokens κείμενο, context=64
    embed 64
    transformer 4, layers=2

εκπαίδευσε Παραμυθάς, κείμενο, steps=600
τύπωσε Παραμυθάς.write("η γάτα", 80)
```

**Νους 2:**

```
νους 2
μοντέλο Παραμυθάς:
    μέγεθος "μικροσκοπικό"      # ή "μικρό", "μεσαίο", "1B", "7B"...
    πλαίσιο 64

σχέδιο Παραμυθάς                # μνήμη, δεδομένα και χρόνος με τις κάρτες σου
εκπαίδευσε Παραμυθάς, κείμενα("βιβλία/"), steps=2000
τύπωσε Παραμυθάς.write("η γάτα", 60)
εξαγωγή Παραμυθάς                # στο Ollama
```

## Κατέβασμα

Από τα [Releases](../../releases/latest):

| Θέλω | Ελληνική έκδοση | Αγγλική έκδοση |
|---|---|---|
| Νους, ελαφριά (χωρίς PyTorch) | `Nous.zip` | `Nous-English.zip` |
| Νους και Νους 2 (εκπαίδευση μοντέλων) | `Nous2.zip` | `Nous2-English.zip` |

Χρειάζεται [Python](https://www.python.org/downloads/) 3.9 ή νεότερη. Η Νους 2 βάζει μόνη της το σωστό PyTorch την πρώτη φορά.

**Windows:** διπλό κλικ στο `nous.bat` και μετά `nous examples\1-γεια.nous`<br>
**Mac, Linux:** `./nous.sh examples/1-γεια.nous`

## Φάκελοι

- [`nous/`](nous): η Νους στα ελληνικά, με οδηγό ([`NOUS.md`](nous/NOUS.md)) και [παραδείγματα](nous/examples)
- [`english/`](english): η Νους στα αγγλικά, με οδηγό ([`NOUS.md`](english/NOUS.md)) και [παραδείγματα](english/examples)

Η Νους είναι και μέσα στον [Κόμβο](https://github.com/niko270576/Kombos), με το Στούντιο της.

## Άδεια

[Apache 2.0](LICENSE)

---

<a id="english"></a>

## English

**Nous** is a programming language made for AI, in **two editions: with Greek keywords and with English keywords**.

- **Nous:** programs, games, apps, AI agents, skills and plugins, connections to models such as Claude and local Ollama models
- **Nous 2:** build and train **your own language models from scratch**, with the architecture of the big open models (RMSNorm, RoPE, SwiGLU, GQA, Mixture of Experts), on NVIDIA, AMD, Intel or Apple graphics cards or on the CPU, and export them to GGUF for Ollama.

A program is Nous 2 when its first line says `nous 2`. Every Nous 1 program still runs.

### Download

From [Releases](../../releases/latest):

| I want | Greek edition | English edition |
|---|---|---|
| Nous, light (no PyTorch) | `Nous.zip` | `Nous-English.zip` |
| Nous and Nous 2 (model training) | `Nous2.zip` | `Nous2-English.zip` |

Needs [Python](https://www.python.org/downloads/) 3.9 or newer. On Windows double-click `nous.bat`, on Mac and Linux run `./nous.sh`.

The English guide is in [`english/NOUS.md`](english/NOUS.md), with [examples](english/examples). Nous also ships inside [Kombos](https://github.com/niko270576/Kombos), with its Studio.

### License

[Apache 2.0](LICENSE)
4).md…]()
