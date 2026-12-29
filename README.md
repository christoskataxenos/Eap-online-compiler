# EAP Online Compiler

[**v1.1.0 — Community Edition**](CHANGELOG.md)

Εργαλεία στον browser για την Ψευδογλώσσα της ΠΛΗ10 και τα διαγράμματα/ψευδοκώδικα της ΠΛΗ11 του Ελληνικού Ανοικτού Πανεπιστημίου.

> **Από φοιτητές για φοιτητές.** Ανεξάρτητο εργαλείο εξάσκησης για την ΠΛΗ10 και την ΠΛΗ11. Οι διαγνωστικοί έλεγχοι αφορούν τη διάλεκτο της εφαρμογής. Για την παράδοση μιας εργασίας ακολουθήστε την εκφώνηση και τις οδηγίες του διδάσκοντα.

[Σύνταξη ΠΛΗ10](LANGUAGE_SPEC.md) · [ΠΛΗ11](PLI11_GUIDE.md) · [Αρχιτεκτονική](ARCHITECTURE.md) · [Πλάνο](ROADMAP.md) · [Αλλαγές](CHANGELOG.md) · [Συντήρηση](MAINTAINERS.md)

[![Άδεια: MIT](https://img.shields.io/badge/License-MIT-purple.svg)](https://opensource.org/licenses/MIT)
[![Vanilla JS](https://img.shields.io/badge/Tech-Vanilla%20JS-F7DF1E.svg?logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Tests](https://img.shields.io/badge/tests-ΠΛΗ10%20%2B%20ΠΛΗ11-brightgreen.svg)](#έλεγχοι)

<p align="center">
  <a href="https://christoskataxenos.com/Eap-online-compiler/index.html?theme=light"><strong>Δοκίμασέ το live</strong></a>
</p>

---

[Αναφορά προβλήματος](https://github.com/christoskataxenos/Eap-online-compiler/issues/new/choose) · [Συνεισφορά / Contributing](CONTRIBUTING.md) · [English](#english)

## Πρώτη δοκιμή

Στον συντάκτη ΠΛΗ10, άνοιξε μια νέα εργασία και εκτέλεσε το παράδειγμα. Το τερματικό πρέπει να εμφανίσει `Hello World`.

```text
ΑΛΓΟΡΙΘΜΟΣ Hello
ΑΡΧΗ
    ΤΥΠΩΣΕ("Hello World")
ΤΕΛΟΣ
```

Για την ΠΛΗ11, ξεκίνα με ένα έτοιμο παράδειγμα από τον [οδηγό διαγραμμάτων](PLI11_GUIDE.md). Πριν δοκιμάσεις αλλαγές σε δική σου εργασία, κράτησε αντίγραφο. Τα δημόσια issues είναι ορατά σε όλους. Μην ανεβάζεις λύσεις εργασιών ή συνδέσμους που περιέχουν τον κώδικά σου.

## English

An independent student project. An earlier student built `plh10.exe`. After running into conflicts with my C setup, I wrote a browser interpreter so students could switch between pseudocode and C without reconfiguring their machines. [Language guide](LANGUAGE_SPEC.md) · [Contributor guide](CONTRIBUTING.md) · [Maintenance and handover](MAINTAINERS.md)

EAP Online Compiler is a browser-based workspace for the Hellenic Open University's PLH10 and PLH11 courses. It gives students a cross-platform alternative to `plh10.exe` (step execution, memory inspector, trace tables, `.eap` support) alongside PLH11 tools that turn Chapter 4 pseudocode into DDP/DFD diagrams, check EAP rules, and build UML/EAP Class Diagrams with OO-pseudocode export.

[Try it online](https://christoskataxenos.com/Eap-online-compiler/index.html?theme=light) or [run the tests and contribute](CONTRIBUTING.md).

## Τι είναι;

Το EAP Online Compiler συγκεντρώνει σε ένα μέρος τον interpreter και debugger της ΠΛΗ10 μαζί με μεταγλωττιστές και σχεδιαστές διαγραμμάτων για την ΠΛΗ11. Τρέχει εξ ολοκλήρου στον browser, χωρίς εγκατάσταση, backend ή εξάρτηση από λειτουργικό σύστημα.

## Πώς ξεκίνησε

Στην ΠΛΗ10 ήθελα να δοκιμάσω έναν αλγόριθμο και μετά να συνεχίσω την άσκησή μου σε C. Αντί γι’ αυτό, έψαχνα τι είχε αλλάξει στο PATH και γιατί το VS Code δεν έβρισκε πια τον GCC.

Χρόνια πριν, ένας άλλος φοιτητής είχε φτιάξει το `plh10.exe` για να μπορούμε να τρέχουμε Ψευδογλώσσα. Όταν έφτασε στα χέρια μου, δυσκολεύτηκα να το συνδυάσω με τα εργαλεία που ήδη χρησιμοποιούσα. Κράτησα την ιδέα του συμφοιτητή μας και έγραψα έναν διερμηνευτή που ανοίγει στον browser. [Η ιστορία του πρώτου interpreter](https://christoskataxenos.com/blog/human-vs-compiler).

Στην ΠΛΗ11 προστέθηκαν τα διαγράμματα. Σήμερα μια καλή συνεισφορά μπορεί να είναι ακόμη και πέντε γραμμές ψευδοκώδικα που δείχνουν πού ο διερμηνευτής δίνει λάθος αποτέλεσμα. Το παράδειγμα γίνεται δοκιμή ώστε ο επόμενος φοιτητής να μπορεί να αλλάξει τον κώδικα και να ελέγξει τι εξακολουθεί να δουλεύει.

## Τι περιλαμβάνει

Μέσα από την αρχική σελίδα ([index.html](index.html)) και το μενού επιλογής μαθήματος έχεις πρόσβαση σε τρεις χώρους εργασίας.

### ΠΛΗ10 - Ψευδογλώσσα Interpreter (`editor.html`)

- Editor CodeMirror με syntax highlighting, αντιστοίχιση παρενθέσεων, αυτόματο κλείσιμο, autocomplete, quick-snippets (`+ Αλγόριθμος`, `+ ΕΑΝ`, `+ ΕΠΙΛΕΞΕ`, `+ ΓΙΑ`, `+ ΕΝΟΣΩ`, `+ Πίνακας`, `+ Εγγραφή`, `+ Διαδικασία`, `+ Συνάρτηση`), μπάρα συμβόλων αφής (`⌨ Σύμβολα`) και εναλλαγή διάταξης Side-by-Side / Πάνω-Κάτω.
- Πλήρης υποστήριξη Ψευδογλώσσας ΕΑΠ: πίνακες 1D/2D, υποπρογράμματα με αναφορά (`%`), `ΕΠΙΛΕΞΕ ... ΠΕΡΙΠΤΩΣΗ`, εγγραφές (`ΤΥΠΟΙ ... ΕΓΓΡΑΦΗ` με πρόσβαση `.πεδίο`) και ενσωματωμένες μαθηματικές συναρτήσεις (`SQRT`/`Τ_Ρ`, `ABS`/`Α_Τ`, `TRUNC`/`Α_Μ`, `ROUND`, `SIN`/`ΗΜ`, `COS`/`ΣΥΝ`, `LN`, `EXP`).
- Φιλικά ελληνικά μηνύματα σφαλμάτων με έξυπνες υποδείξεις πρωτοετών (`=` αντί `:=`, παράλειψη `;`, ομόγλυφοι ελληνικοί/λατινικοί χαρακτήρες, έλεγχος σταθερών & διαίρεσης με το μηδέν).
- Αληθινός εκπαιδευτικός Debugger: **Breakpoints (`●`)** με κλικ στον αριθμό γραμμής, χρονομηχανή **`◀ ΠΙΣΩ` (Step Back)**, **Προκαθορισμένα Δεδομένα Εισόδου (Auto-Input)** για αυτόματο γέμισμα των `ΔΙΑΒΑΣΕ`, οπτική **Στοίβα Κλήσεων (Call Stack)** και δείκτες `▲ i`, `▲ j`, `▲ middle` κάτω από τα κελιά πινάκων 1D.
- **Πίνακας Τιμών Μορφής ΕΑΠ** (μία στήλη ανά μεταβλητή, φίλτρο Watch) με 1-κλικ αντιγραφή πίνακα για το MS Word και εξαγωγή πλήρους αναφοράς σε πραγματικό αρχείο **`.docx` (`📄 .docx`)**.
- Διαχείριση πολλαπλών ασκήσεων (**`📁 Εργασίες`**) με πτυσσόμενο πλαίσιο **`📝 Εκφώνηση`**, άνοιγμα/αποθήκευση `.eap` (Windows-1253 & UTF-8) και shareable URLs (`Deflate-Raw #z=` & `LZ-String`).

### ΠΛΗ11 - Ψευδοκώδικας σε ΔΔΠ και ΔΡΔ (`pli11.html`)

- Μεταγλώττιση ψευδοκώδικα Κεφ. 4 (Σχήμα 4.28) σε ΔΔΠ SVG με ζεύγη δεδομένων (`○→`), σημαίες ελέγχου (`●→`), ρόμβους επιλογής (`◇`), βρόχους (`↻`) και ανίχνευση ΚΜ / ΚΔ.
- Αντίστροφη σύνθεση ΔΡΔ Επιπέδου 1 & Διαγράμματος Πλαισίου (Επίπεδο 0) από τον ψευδοκώδικα, με διατήρηση χειροκίνητων μετακινήσεων (`Undo/Redo`), διπλό κλικ για μετάβαση στη γραμμή κώδικα και δεξί κλικ πάνω σε κόμβο για γρήγορο `@ALIAS` / `@KM`.
- **Αυτόματο Λεξικό Δεδομένων ΔΡΔ** με επεξεργάσιμο συμβολισμό ΕΑΠ (`=`, `+`, `[ | ]`, `{ }`), αντίγραφή πίνακα για Word και έλεγχο ισορροπίας ΔΡΔ (*Μαύρες Τρύπες, Θαύματα, Επίπεδο 0 ↔ 1*).
- Έλεγχος κανόνων ΕΑΠ (`E01`-`E12`) με εικονίδια στο περιθώριο γραμμών (`❌`/`⚠️`) και κουμπιά **`🔧 Αυτόματη Διόρθωση` (Quick-Fix)** με 1 κλικ.
- **Οπτικός Επεξεργαστής Mermaid χωρίς Κώδικα (`mermaid-visual-editor.js`):** Ελεύθερο Drag & Drop κόμβων, ετικετών ροών & υπογραφημάτων πάνω στο SVG, Click-to-Style popover, επιλογές γραμμών/αποστάσεων και ασπρόμαυρη λειτουργία Word χωρίς καμία αλλαγή στον κώδικα.
- Εξαγωγή 300+ DPI PNG/SVG (με `pHYs` DPI metadata για το Word) και πλήρους παραδοτέου σε πραγματικό αρχείο **`.docx` (`📄 .docx`)**.
- 📘 Αναλυτικός οδηγός χρήσης: [PLI11_GUIDE.md](PLI11_GUIDE.md).

### ΠΛΗ11 - Διαγράμματα κλάσεων (`pli11-classes.html`)

- Υβριδικός σχεδιαστής με αμφίδρομο συγχρονισμό ανάμεσα σε DSL κειμένου (CodeMirror), οπτικό builder και δεξί κλικ απευθείας πάνω στις κλάσεις του SVG καμβά (`+ Πεδίο`, `+ Μέθοδος`).
- Υποστήριξη κληρονομικότητας (`◁`), συναρμογής (`◇`), σύνθεσης (`◆`), συσχετίσεων με πληθικότητες (`1`, `0..1`, `1..*`, `0..*`, `*`, `7..15`), εξαρτήσεων (`..>`) και κλάσεων συσχέτισης (`::` και `ΣΥΣΧΕΤΙΣΗ Όνομα (Α, Β)`), με Drag & Drop + `Undo/Redo`.
- Οπτική επεξεργασία Mermaid `classDiagram` χωρίς αλλαγή κώδικα, Quick-Fix κουμπιά στον Έλεγχο ΕΑΠ, 1-κλικ `Αντιγραφή PNG (Word)`, επιλογέας A4 καμβά και εξαγωγή πλήρους παραδοτέου σε **`.docx` (`📄 .docx`)**.
- **100% Offline PWA:** Τοπικό `vendor/mermaid.min.js`, `manifest.json` και Service Worker (`sw.js`) ώστε όλα τα εργαλεία να λειτουργούν πλήρως χωρίς internet.

## Παραδείγματα σύνταξης (ΠΛΗ11)

Ψευδοκώδικας Κεφ. 4 που παράγει ΔΔΠ και ΔΡΔ στο `pli11.html`:

```text
PROCEDURE EXEC_M3_M4
  LOCAL VAR Δ, Κ, Ι, Ρ, Ε, Φ;
  ΑΡΧΙΚΟΠΟΙΗΣΕ Δ, Κ, Ι, Ρ, Ε, Φ;
  CALL GET_Δ(Δ);
  CALL EXEC_M1(Κ);
  CALL CALC_M3(Κ, Δ, Ι, Ρ);
  CALL CALC_M4(Ι, Ε, Φ);
END_PROCEDURE;
```

Ορισμός κλάσεων και σχέσεων που συγχρονίζεται αμφίδρομα με τον οπτικό builder στο `pli11-classes.html`:

```text
ΚΛΑΣΗ Φορτηγό ΕΠΕΚΤΕΙΝΕΙ Όχημα
  ΚΑΤΗΓΟΡΗΜΑΤΑ
    ΑριθμόςΑξόνων: Number;
ΤΕΛΟΣ

ΣΧΕΣΕΙΣ
  Όχημα (1) -- (1..*) Αποστολή : Διεκπεραιώνει
  Αποστολή (1) <>-- (1..*) Πακέτο
```

## Συντομεύσεις

| Συντόμευση | Δράση |
| :--- | :--- |
| `Ctrl+Space` | Αυτόματη συμπλήρωση (Autocomplete) σε όλους τους editors |
| `F5` | Εκτέλεση — με αυτόματη παύση σε Breakpoints `●` (ΠΛΗ10), Μεταγλώττιση (ΔΔΠ/ΔΡΔ) ή Σχεδίαση (Κλάσεις) |
| `F8` | Συνέχεια εκτέλεσης μέχρι το επόμενο Breakpoint ή το τέλος (ΠΛΗ10) |
| `F10` / `Shift+F10` | Επόμενο βήμα (`ΒΗΜΑ ▶`) / Επιστροφή στο προηγούμενο βήμα (`◀ ΠΙΣΩ`) στην ΠΛΗ10 |
| `Ctrl+Z` / `Ctrl+Y` | Αναίρεση / Επανάληψη μετακίνησης κόμβων στους καμβάδες ΔΔΠ, ΔΡΔ, Κλάσεων & Mermaid |
| `Ctrl+Shift+F` | Μορφοποίηση κώδικα σε όλους τους editors |

## Live demo

**[Άνοιξε τον EAP Online Compiler](https://christoskataxenos.com/Eap-online-compiler/index.html?theme=light)**

## Εγκατάσταση και χρήση

Δεν χρειάζεται εγκατάσταση dependencies ή build step για να χρησιμοποιήσεις την εφαρμογή.

```bash
git clone https://github.com/christoskataxenos/Eap-online-compiler.git
cd Eap-online-compiler
```

Άνοιξε το `index.html`, το `editor.html`, το `pli11.html` ή το `pli11-classes.html` σε οποιονδήποτε σύγχρονο browser.

## Έλεγχοι

Χρειάζεσαι Node.js για να τρέξεις όλο το test suite:

```bash
npm test
```

Οι έλεγχοι καλύπτουν τον ΠΛΗ10 interpreter και 66 `.eap` αρχεία από την ύλη, τον ΠΛΗ11 ΔΔΠ/ΔΡΔ compiler/validator/reverse builder και τον ΠΛΗ11 parser, validator, serializer και SVG renderer για διαγράμματα κλάσεων.

## Δομή του project

```text
.
├── index.html                  # Landing page με επιλογή ΠΛΗ10 / ΠΛΗ11
├── landing.css                 # Styles του landing page (index.html)
├── common.js                   # Shared UI utilities: theme/FOUC, toast, modals, workspaces («Οι Εργασίες μου»),
│                               #   notes drawer, touch symbol bar, share permalinks (#z= Deflate / LZ-String)
├── docx-exporter.js            # Pure-JS OpenXML (.docx) generator (A4, 300 DPI PNGs, Word tables & code blocks)
├── mermaid-visual-editor.js    # Zero-code visual SVG editor για διαγράμματα Mermaid (drag & drop, στυλ, undo/redo)
├── diagram-viewport.js         # Shared pan/zoom engine για τα SVG διαγράμματα + drag helper
│                               #   για resizers — window.EAPViewport
├── manifest.json               # Web App Manifest για εγκατάσταση ως Desktop/Mobile PWA
├── sw.js                       # Offline Cache-First Service Worker (100% λειτουργία χωρίς σύνδεση)
├── editor.html                 # ΠΛΗ10 Editor και Debugger
├── app.v6.js                   # ΠΛΗ10 UI controller
├── core.v6.js                  # ΠΛΗ10 Interpreter core
├── eap-mode.js                 # ΠΛΗ10 CodeMirror grammar mode
├── examples.js                 # ΠΛΗ10 Παραδείγματα ύλης
├── pli11.html                  # ΠΛΗ11 Ψευδοκώδικας -> ΔΔΠ/ΔΡΔ Workspace
├── pli11.css                   # ΠΛΗ11 Scoped styles & subnav
├── pli11-app.js                # ΠΛΗ11 ΔΔΠ/ΔΡΔ UI controller & ΔΡΔ Builder
├── pli11-core.js               # ΠΛΗ11 ΔΔΠ/ΔΡΔ Parser, Validator & Reverse Builder
├── pli11-renderer.js           # ΠΛΗ11 SVG renderers (ΔΔΠ & ΔΡΔ) + PNG/SVG export
├── pli11-mode.js               # ΠΛΗ11 CodeMirror grammar mode & autocomplete
├── pli11-examples.js           # ΠΛΗ11 Παραδείγματα ΟΣΣ2, ΓΕ1 & ΟΕ1
├── pli11-classes.html          # ΠΛΗ11 Διαγράμματα Κλάσεων Studio
├── pli11-classes-app.js        # ΠΛΗ11 Κλάσεις UI controller, Builder & Drag-Drop
├── pli11-classes-core.js       # ΠΛΗ11 Κλάσεις Parser, Validator, OO-Ψευδοκώδικας & Mermaid
├── pli11-classes-renderer.js   # ΠΛΗ11 Κλάσεις SVG engine + auto-layout + PNG/SVG export
├── pli11-classes-mode.js       # ΠΛΗ11 Κλάσεις CodeMirror grammar mode & autocomplete
├── pli11-classes-examples.js   # ΠΛΗ11 Κλάσεις Παραδείγματα ΓΕ1 2022-2026 & ΟΣΣ2
├── style.css                   # Κοινά θέματα (Light / Dark), layout, shared components & a11y
└── tests/                      # Tests ΠΛΗ10 (.eap + unit) & ΠΛΗ11
```

## Τεχνολογίες

- JavaScript: Vanilla JS / ES6+ (χωρίς build step)
- Editor: CodeMirror 5
- Diagrams: Custom SVG Engine (ΕΑΠ ΔΔΠ, ΔΡΔ, Κλάσεις) + Mermaid.js preview
- Frontend: HTML5 και CSS3
- Tests: Node.js test runner
- Libraries: LZ-String και CodeMirror vendor builds

## Συνεισφορά και βελτιώσεις από labrouss

Στο κύριο αποθετήριο ενσωματώθηκαν οι παρακάτω βελτιώσεις από το fork του [labrouss](https://github.com/labrouss/Eap-online-compiler):

- Υποστήριξη κωδικοποίησης Windows-1253 για παλαιότερα `.eap` αρχεία χωρίς αλλοίωση ελληνικών χαρακτήρων.
- Αυτόματη συμπλήρωση autocomplete για τη δομή `ΕΠΑΝΑΛΑΒΕ ... ΜΕΧΡΙΣ_ΟΤΟΥ`.
- Μετατροπή της βοήθειας σύνταξης από browser alert σε modal παράθυρο διαλόγου.
- Επίλυση διπλής εκτύπωσης στο τερματικό κατά την ανάγνωση εισόδου (`ΔΙΑΒΑΣΕ`).
- Αυτόματη εμφάνιση του ονόματος προγράμματος στην κορυφή του editor.
- Διατήρηση επιλογής Light / Dark Mode στο `localStorage`.
- Ενσωμάτωση άδειας χρήσης MIT.

## Συνεισφορά

Αν είσαι φοιτητής του ΕΑΠ και θέλεις να βελτιώσεις το εργαλείο:

1. Κάνε fork το repository.
2. Δημιούργησε ένα feature branch.
3. Τρέξε `npm test`.
4. Άνοιξε Pull Request με σύντομη περιγραφή της αλλαγής.

## Άδεια χρήσης

Το project διατίθεται με την [MIT License](LICENSE).

---

Developed by **[Christos Kataxenos](https://www.linkedin.com/in/christoskataxenos/)**.
