# Middle East Border Comparison · Σύγκριση συνόρων της Μέσης Ανατολής

[English](#english) · [Ελληνικά](#ελληνικά)

> This map illustrates a proposal published in 2006. It is shown for information only and is not an endorsement.
>
> Ο χάρτης απεικονίζει μια πρόταση που δημοσιεύτηκε το 2006. Παρουσιάζεται μόνο για ενημέρωση και δεν αποτελεί υποστήριξή της.

---

## English

An interactive map that fades between today's Middle East borders and the borders proposed by Ralph Peters in
"Blood Borders" (*Armed Forces Journal*, June 2006).

**Open the app:** https://griego62.github.io/image-comparison/
(Greek version: https://griego62.github.io/image-comparison/el/)

It works in any modern browser, on a computer or a phone. Nothing to install, no account.

### How to use it

| Control | What it does |
|---|---|
| **Slider** | Drag from *Before* (0%, today's borders) to *After* (100%, the 2006 proposal). In between, the two maps are blended. |
| **0% · 25% · 50% · 75% · 100%** | Jump straight to that blend. |
| **Auto-Fade** | Plays the change on its own: from *Before* to *After* and back, every 6 seconds. Press again to pause; press once more to continue from where it stopped. |
| **Focus Map** | Hides the panels and enlarges the map, keeping only the slider. Press **Exit Focus** to return. |
| **Hide Top / Hide Bottom** | Hides either panel. Press **Show Top** or **Show Bottom** (above the map, or in the top panel) to bring it back. |
| **Alignment** | Fine-tunes the position and size of the *After* map. Not needed: both maps already line up exactly. |
| **Ελληνικά / English** | Switches language. |

The page opens at 0%, showing only today's borders.

### Reading the map

On the *After* map, colours show what happens to each country, and dark red lines are new borders:

| Colour | Meaning |
|---|---|
| Purple | New state |
| Green | Gains territory |
| Orange | Loses territory |
| Yellow | Gains and loses |
| Grey stripes | Status undetermined (West Bank) |
| Light grey | Unchanged |

On the *Before* map, countries affected by the proposal are shaded beige.

### How the maps were made

- **Base map:** [Natural Earth](https://www.naturalearthdata.com/) 1:10m data, which is in the public domain.
  The *Before* map shows who controls territory today, so disputed areas such as the Golan Heights and Kashmir follow
  Natural Earth's choices.
- **Proposed borders:** an original, approximate redraw. New borders follow real province boundaries where possible,
  with a few short lines placed by hand where the proposal splits a province. They were checked against Peters'
  article and the map published with it. No artwork from the original publication is used.
- **Israel:** pre-1967 lines come from Natural Earth's disputed-areas data. The Golan Heights go to Syria, and
  East Jerusalem joins the West Bank, which is shown as "status undetermined".
- **Known limits:** Gaza is not mentioned in the article and is drawn unchanged. Azad Kashmir is drawn with Pakistan.
  At this scale, borders can be off by a few kilometres.

### Files

| File | Purpose |
|---|---|
| `index.html`, `before.svg`, `after.svg` | English app and maps |
| `el/index.html`, `el/before.svg`, `el/after.svg` | Greek app and maps |

The app is three static files per language, with no external code or tracking. To run it locally, download the
repository and open `index.html` in a browser.

### Credits

- Proposal: Ralph Peters, "Blood Borders: How a better Middle East would look", *Armed Forces Journal*, June 2006.
- Map data: Natural Earth (public domain).

---

## Ελληνικά

Διαδραστικός χάρτης που περνά σταδιακά από τα σημερινά σύνορα της Μέσης Ανατολής στα σύνορα που πρότεινε ο
Ralph Peters στο άρθρο «Blood Borders» (*Armed Forces Journal*, Ιούνιος 2006).

**Άνοιγμα της εφαρμογής:** https://griego62.github.io/image-comparison/el/
(αγγλική έκδοση: https://griego62.github.io/image-comparison/)

Λειτουργεί σε κάθε σύγχρονο πρόγραμμα περιήγησης, σε υπολογιστή ή κινητό. Δεν χρειάζεται εγκατάσταση ούτε λογαριασμός.

### Οδηγίες χρήσης

| Χειριστήριο | Τι κάνει |
|---|---|
| **Δρομέας** | Σύρετέ τον από το *Πριν* (0%, σημερινά σύνορα) στο *Μετά* (100%, η πρόταση του 2006). Ενδιάμεσα, οι δύο χάρτες εμφανίζονται μαζί. |
| **0% · 25% · 50% · 75% · 100%** | Μεταβαίνει απευθείας σε αυτό το ποσοστό. |
| **Αυτόματη εναλλαγή** | Δείχνει την αλλαγή αυτόματα: από το *Πριν* στο *Μετά* και πίσω, κάθε 6 δευτερόλεπτα. Πατήστε ξανά για παύση· πατήστε άλλη μία φορά για να συνεχίσει από εκεί που σταμάτησε. |
| **Εστίαση στον χάρτη** | Κρύβει τα πλαίσια και μεγαλώνει τον χάρτη, κρατώντας μόνο τον δρομέα. Πατήστε **Έξοδος από εστίαση** για επιστροφή. |
| **Απόκρυψη επάνω / Απόκρυψη κάτω** | Κρύβει το αντίστοιχο πλαίσιο. Πατήστε **Εμφάνιση επάνω** ή **Εμφάνιση κάτω** (πάνω από τον χάρτη ή στο επάνω πλαίσιο) για να το επαναφέρετε. |
| **Στοίχιση** | Ρυθμίζει τη θέση και το μέγεθος του χάρτη *Μετά*. Δεν χρειάζεται: οι δύο χάρτες ταιριάζουν ήδη ακριβώς. |
| **English / Ελληνικά** | Αλλάζει γλώσσα. |

Η σελίδα ανοίγει στο 0%, δείχνοντας μόνο τα σημερινά σύνορα.

### Πώς διαβάζεται ο χάρτης

Στον χάρτη *Μετά*, τα χρώματα δείχνουν τι συμβαίνει σε κάθε χώρα και οι σκούρες κόκκινες γραμμές είναι τα νέα σύνορα:

| Χρώμα | Σημασία |
|---|---|
| Μωβ | Νέο κράτος |
| Πράσινο | Κερδίζει εδάφη |
| Πορτοκαλί | Χάνει εδάφη |
| Κίτρινο | Κερδίζει και χάνει |
| Γκρι ρίγες | Ακαθόριστο καθεστώς (Δυτική Όχθη) |
| Ανοιχτό γκρι | Χωρίς αλλαγή |

Στον χάρτη *Πριν*, οι χώρες που επηρεάζονται από την πρόταση είναι χρωματισμένες μπεζ.

### Πώς φτιάχτηκαν οι χάρτες

- **Υπόβαθρο:** δεδομένα [Natural Earth](https://www.naturalearthdata.com/) κλίμακας 1:10m, κοινό κτήμα.
  Ο χάρτης *Πριν* δείχνει ποιος ελέγχει σήμερα κάθε περιοχή, οπότε αμφισβητούμενες περιοχές, όπως τα Υψίπεδα του
  Γκολάν και το Κασμίρ, ακολουθούν τις επιλογές του Natural Earth.
- **Προτεινόμενα σύνορα:** πρωτότυπη σχεδίαση κατά προσέγγιση. Τα νέα σύνορα ακολουθούν, όπου είναι δυνατόν, τα
  πραγματικά όρια επαρχιών, με λίγες σύντομες γραμμές σχεδιασμένες με το χέρι όπου η πρόταση χωρίζει μια επαρχία.
  Ελέγχθηκαν με βάση το άρθρο του Peters και τον χάρτη που δημοσιεύτηκε μαζί του. Δεν χρησιμοποιείται υλικό από
  την αρχική δημοσίευση.
- **Ισραήλ:** οι γραμμές πριν από το 1967 προέρχονται από τα δεδομένα αμφισβητούμενων περιοχών του Natural Earth.
  Τα Υψίπεδα του Γκολάν περνούν στη Συρία και η Ανατολική Ιερουσαλήμ στη Δυτική Όχθη, που εμφανίζεται με
  «ακαθόριστο καθεστώς».
- **Περιορισμοί:** η Γάζα δεν αναφέρεται στο άρθρο και εμφανίζεται χωρίς αλλαγή. Το Αζάντ Κασμίρ εμφανίζεται ως
  μέρος του Πακιστάν. Σε αυτή την κλίμακα, τα σύνορα μπορεί να αποκλίνουν κατά λίγα χιλιόμετρα.

### Αρχεία

| Αρχείο | Χρήση |
|---|---|
| `index.html`, `before.svg`, `after.svg` | Αγγλική εφαρμογή και χάρτες |
| `el/index.html`, `el/before.svg`, `el/after.svg` | Ελληνική εφαρμογή και χάρτες |

Η εφαρμογή αποτελείται από τρία στατικά αρχεία ανά γλώσσα, χωρίς εξωτερικό κώδικα ή παρακολούθηση. Για να την
ανοίξετε στον υπολογιστή σας, κατεβάστε το αποθετήριο και ανοίξτε το `index.html` σε πρόγραμμα περιήγησης.

### Πηγές

- Πρόταση: Ralph Peters, «Blood Borders: How a better Middle East would look», *Armed Forces Journal*, Ιούνιος 2006.
- Δεδομένα χάρτη: Natural Earth (κοινό κτήμα).
