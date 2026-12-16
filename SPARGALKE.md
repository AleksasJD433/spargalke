# DevOps egzamino špargalkė (bash · git · GitHub Actions)

> Greita paieška terminale: `grep -n "needs" SPARGALKE.md`
> Savo senų sprendimų paieška: `grep -rn "needs" ~/DevOps --include=*.yml`

**Turinys:** 0. Eiga · 1. Repo pradžia · 2. Skripto šablonas · 3. Testo šablonas · 4. Workflow šablonas · 5. Git + PR ciklas · 6. gh komandos · 7. Sąlygos ir nukreipimai · 8. Klaida → taisymas · 9. Prieš atiduodant

---

## 0. Egzamino eiga (ką daryti iš eilės)

1. **Perskaityk VISĄ užduotį** ir pasibrauk: failų vardai, šakos vardas, tikslūs pranešimai, išėjimo kodai.
2. `cd` į teisingą aplanką → repo (šablonas / clone) → `git remote -v`.
3. Skriptas → paleisk ranka su keliais argumentais + `echo $?` po kiekvieno.
4. Testas → paleisk su **sugadintu** ir su **geru** skriptu: kodas turi būti 1 ir 0.
5. Workflow → `git add` → `commit` → `push` → `gh run list` / `gh pr checks --watch`.
6. Galas – skyrius 9.

---

## 1. Repozitorijos pradžia

```bash
cd ~/DevOps                      # aplankas atsiras TEN, KUR ESI
gh auth status                   # ar prisijungęs (jei ne: gh auth login)

# A) Iš šablono – viena komanda (sukuria GitHub'e + parsisiunčia)
gh repo create REPO --template SAVININKAS/SABLONAS --public --clone

# B) Mygtukas „Use this template → Create a new repository“, tada:
gh repo clone MANO_VARDAS/REPO

cd REPO
git remote -v                    # origin → MANO_VARDAS/REPO (ne dėstytojo!)
ls -la                           # .github matosi tik su -a
```

| Situacija | Ką daryti |
|---|---|
| Pasiūlyti pataisymą svetimam projektui | **fork** (`gh repo fork`) – susietas su originalu, PR į originalą |
| Pradėti SAVO projektą pagal pavyzdį | **Use this template** (`gh repo create --template`) – nepriklausoma repo |
| Turėti savo GitHub repo kompiuteryje | **clone** (`gh repo clone`) – nieko nekuria GitHub'e |

- `gh repo clone MANO/REPO` → „Could not resolve“ = repo dar nesukurta.
- Klonavai dėstytojo repo → `git push` 403. Tikrink `git remote -v`.

---

## 2. Skripto šablonas

```bash
#!/usr/bin/env bash

# --- argumentų patikra: VISADA pirma, instrukcija į stderr, exit 2 ---
if [[ $# -ne 1 ]]; then
    echo "Naudojimas: $0 AMZIUS" >&2
    exit 2
fi

# --- ribos: -lt  <   -le  <=   -gt  >   -ge  >=   -eq  ==   -ne  != ---
if [[ $1 -lt 7 ]]; then
    echo "Nemokamai"
elif [[ $1 -le 18 ]]; then          # 18 DAR patenka (-le)
    echo "Su nuolaida"
else
    echo "Pilna kaina"
fi
```

Ribos tikrinimas: paleisk **ant ribos ir šalia jos** – pvz. 6, 7, 18, 19 ir be argumento.
`bash bilietas.sh 6; echo $?` → `Nemokamai` / `0`. Be argumento → instrukcija stderr, `2`.

Kiti dažni gabalai:

```bash
# visi argumentai po vieną
for x in "$@"; do echo "Preke: $x."; done

# pasirinkimas pagal pirmą argumentą
veiksmas="$1"; shift              # dabar "$@" – likę argumentai
case "$veiksmas" in
    sarasas) echo "..." ;;
    kiek)    echo "$#" ;;
    *)       echo "Nera tokio pasirinkimo" >&2; exit 2 ;;
esac

# failas / aplankas
if [[ -d "$aplankas" && -f "$aplankas/$failas" ]]; then echo "Yra"; fi

# klausimas vartotojui
read -p "Testi? (y/n) " ats
if [[ "$ats" == "y" ]]; then echo taip; else exit 0; fi   # atsisakymas – ne klaida

# ar git turi pakeitimų
if [[ -z "$(git status --porcelain)" ]]; then echo "nera ka commitinti"; exit 0; fi
```

Po sukūrimo: `chmod +x failai/skriptas.sh`.

---

## 3. Testo šablonas (kopijuok ir keisk)

Taisyklės: kiekviena patikra paleidžia skriptą → `if` → klaidą **skaičiuoja**, `exit` **niekur viduje**.
Jei teste yra `set -e`: `X=$(skriptas)` su ne 0 kodu **nutraukia testą** → rašyk `X=$(skriptas) || true`.
Sėkmės pranešimas – tik kai klaidų 0. **Paskutinė eilutė nustato kodą.**

```bash
#!/usr/bin/env bash
cd "$(dirname "$0")"        # testas veikia paleistas iš bet kur (ir iš repo šaknies)
S=./oras.sh                 # <-- KEISTI: tikrinamas skriptas
KLAIDA=0

# 1) TEKSTAS (stdout)
GAUTA=$("$S" 15)
if [[ "$GAUTA" == "Vėsu" ]]; then
    echo "✅ 15: $GAUTA"
else
    echo "❌ 15: laukta Vėsu, gauta $GAUTA"
    KLAIDA=$((KLAIDA + 1))
fi

# 2) IŠĖJIMO KODAS = konkretus skaičius (pvz. be argumento -> 2)
KODAS=0
"$S" > /dev/null 2>&1 || KODAS=$?     # || – veikia ir su set -e (testas nenutrūksta)
if [[ $KODAS -eq 2 ]]; then
    echo "✅ be argumento: kodas 2"
else
    echo "❌ be argumento: laukta 2, gauta $KODAS"
    KLAIDA=$((KLAIDA + 1))
fi

# 3) INSTRUKCIJA EINA Į STDERR (tvarka svarbi: 2>&1 PRIEŠ >/dev/null)
KLAIDOS_TEKSTAS=$("$S" 2>&1 >/dev/null) || true   # || true – kad set -e nenutrauktų
if [[ "$KLAIDOS_TEKSTAS" == Naudojimas* ]]; then      # * be kabučių = „prasideda“
    echo "✅ instrukcija stderr"
else
    echo "❌ instrukcija stderr: gauta [$KLAIDOS_TEKSTAS]"
    KLAIDA=$((KLAIDA + 1))
fi

# 4) STDOUT TUŠČIAS (pvz. be argumento)
OUT=$("$S" 2>/dev/null) || true
if [[ -z "$OUT" ]]; then
    echo "✅ stdout tuscias"
else
    echo "❌ stdout netuscias: [$OUT]"
    KLAIDA=$((KLAIDA + 1))
fi

# 5) TURI PAVYKTI (kodas 0) / 6) TURI NEPAVYKTI (kodas ne 0)
if "$S" 20 > /dev/null 2>&1; then echo "✅ 20 pavyksta"; else echo "❌ 20 nepavyko"; KLAIDA=$((KLAIDA + 1)); fi
if ! "$S" a b > /dev/null 2>&1; then echo "✅ 2 argumentai atmesti"; else echo "❌ 2 argumentai priimti"; KLAIDA=$((KLAIDA + 1)); fi

# --- PABAIGA ---
if [[ $KLAIDA -eq 0 ]]; then
    echo "Ribų patikros pavyko"
fi
[[ $KLAIDA -eq 0 ]]          # 0 klaidų -> kodas 0, kitaip 1  (=> CI raudonas)
```

Kitos patikros, kurių gali prireikti:

```bash
[[ -f "rezultatas.txt" ]]               # failas sukurtas
grep -q "tekstas" rezultatas.txt        # failo viduje yra eilutė (kodas 0 = rasta)
[[ "$GAUTA" == *"dalis"* ]]             # tekste yra dalis
[[ $(wc -l < failas.txt) -eq 3 ]]       # failas turi 3 eilutes
```

Patikrinti testą: `./ribu-testas.sh; echo $?` – su **sugadintu** skriptu turi būti ❌ ir `1`, su geru – visi ✅ ir `0`.
Derinimas: `bash -x ./testas.sh` (rodo kiekvieną komandą su reikšmėmis).

---

## 4. Workflow šablonas (`.github/workflows/VARDAS.yml`)

```yaml
name: Oro testai                     # viso workflow vardas

on:
  push:
  pull_request:                      # kad pasileistų ir per PR

jobs:
  testai:                            # ← darbo ID (jį rašai į needs)
    name: Oras-testas                # ← (nebūtina) rodomas darbo vardas – šalia runs-on
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6    # be šito mašina tuščia
      - name: Paleisti testą         # „-“ = naujas žingsnis
        run: ./oras-testas.sh        #   tas pats žingsnis (be „-“)
        working-directory: failai    #   tas pats žingsnis

  ribu-testai:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - name: Paleisti ribų testą
        run: ./ribu-testas.sh
        working-directory: failai

  diegimas:
    needs: [testai, ribu-testai]     # ID, NE name; laukia VISŲ
    runs-on: ubuntu-latest
    steps:                           # privalomas visada
      - run: echo "Diegimas atliktas"
```

YAML taisyklės:
- Įtraukos **tik tarpais** (po 2), jokio Tab. Darbai (`testai`, `ribu-testai`, `diegimas`) – tame pačiame stulpelyje.
- Kiekvienas žingsnis turi `run:` **arba** `uses:`. `- name:` vienas = tuščias, negaliojantis žingsnis.
- `run:` vykdomas **repo šaknyje** → arba `working-directory: failai` prie KIEKVIENO žingsnio, arba `run: ./failai/x.sh`.
- Be `needs` darbai vyksta **lygiagrečiai**. Su `needs` – laukia; jei kuris nepavyko → priklausomas **skipped**.
- Kelios komandos viename žingsnyje:
  ```yaml
      - run: |
          whoami
          pwd
  ```
- Vietoj `chmod`: `run: bash ./x.sh`. Arba `git update-index --chmod=+x failai/x.sh` + commit.
- Su `push` + `pull_request` kiekvienas darbas PR'e rodomas **du kartus** – tai normalu.
- Visi failai `.github/workflows/` pasileidžia po push – seną nereikalingą ištrink.

---

## 5. Git + PR ciklas

```bash
git switch -c VARDAS-kartojimas            # nauja šaka (būk ant main, kai kuri)
# ... pakeitimai ...
chmod +x failai/*.sh
git status                                 # ką keičiau?
git add .
git commit -m "Pridėtas testas ir workflow"
git push -u origin VARDAS-kartojimas       # -u tik pirmą kartą
gh pr create --fill                        # BŪDAMAS SAVO ŠAKOJE (ne main)
gh pr checks --watch                       # laukti patikrų

# ❌ → rasti priežastį
gh run list
gh run view <ID> --log-failed

# taisymas toje pačioje šakoje
git add . && git commit -m "Pataisyta riba" && git push

gh pr merge --merge                        # kai viskas žalia
git switch main && git pull                # atnaujinti vietinę main
```

Tiesiai į main (kai užduotis taip sako): `git add . && git commit -m "..." && git push`.

| Komanda | Ką daro |
|---|---|
| `git branch -vv` | šakos + su kuo susietos, ahead/behind |
| `git branch -a` | lokalios + remote |
| `git log --oneline -5` | paskutiniai commit'ai |
| `git diff` | nepridėti pakeitimai |
| `git restore failas` | atšaukti nepridėtus pakeitimus faile |
| `git push origin --delete saka` | ištrinti šaką GitHub'e |
| `git branch -d saka` / `-D` | ištrinti lokalią (sujungtą / priverstinai) |
| `git fetch --prune` | išvalyti ištrintas remote šakas |
| `gh pr create --base main --head saka` | PR iš konkrečios šakos |

---

## 6. gh komandos

```bash
gh run list                        # paleidimai + ID + ✓/X
gh run view <ID>                   # vienas paleidimas: darbai, žingsniai
gh run view <ID> --log             # visas log'as
gh run view <ID> --log-failed      # tik nepavykę žingsniai
gh run view <ID> --log | grep -E "❌|Error"
gh run watch                       # stebėti gyvai
gh run rerun <ID>                  # paleisti iš naujo
gh pr list / gh pr view --web      # PR'ai
gh pr checks --watch               # PR patikros gyvai
gh pr merge --merge                # sujungti
gh repo view --web                 # atidaryti repo naršyklėje
gh <bet kas> --help                # USAGE + EXAMPLES
```

---

## 7. Sąlygos ir nukreipimai

| Sąlyga | Reikšmė |
|---|---|
| `-eq -ne -lt -le -gt -ge` | skaičiai (`[[ $# -ne 1 ]]`) |
| `==  !=` | tekstas (`[[ "$x" == "y" ]]`) |
| `== Naud*` (be kabučių) | prasideda |
| `== *dalis*` | yra viduje |
| `-z "$x"` / `-n "$x"` | tuščias / netuščias |
| `-f` / `-d` / `-e` | failas / aplankas / bet kas |
| `&&` / `\|\|` / `!` | ir / arba / apverčia sėkmę |

| Užrašas | Kur kas nueina |
|---|---|
| `$(cmd)` | pagauna TIK stdout |
| `$(cmd 2>&1)` | abu |
| `$(cmd 2>&1 >/dev/null)` | TIK stderr |
| `cmd >/dev/null 2>&1` arba `&>/dev/null` | nieko (rūpi tik `$?`) |
| `cmd 2>/dev/null` | stderr išmestas |
| `echo "..." >&2` | rašyti į stderr |

Kodai: `0` pavyko · `1` klaida · `2` blogas naudojimas · `126` nėra `+x` · `127` failas/komanda nerasta.
`$?` imk **iškart** po komandos. `$#` – argumentų skaičius, `$0` – skripto vardas, `"$@"` – visi argumentai.

Kintamieji: `x="reikšmė"` (be tarpų prie `=`), naudoti `"$x"` (su `$` ir kabutėmis).

---

## 8. Klaida → priežastis → taisymas

| Matai | Priežastis | Taisymas |
|---|---|---|
| `Permission denied` / kodas 126 | nėra vykdymo teisės | `chmod +x failas.sh` → commit → push |
| `No such file or directory` / 127 | blogas kelias / ne tas aplankas | `pwd`; `working-directory: failai`; yra `checkout`? |
| Testas rašo ❌, bet CI žalias | testas baigiasi kodu 0 | paskutinė eilutė `[[ $KLAIDA -eq 0 ]]` |
| PR'e nėra naujo darbo | neišsiųstas yml / YAML klaida | `git status`, įtraukos, `gh run list` |
| `has no upstream branch` | nauja šaka | `git push -u origin SAKA` |
| `upstream ... does not match` | šaka susieta su `origin/main` | `git push -u origin SAKA` (NE `HEAD:main`) |
| `No commits between main and ...` | nebuvo commit / push | `git commit` → `git push` |
| `must be on a branch named differently than main` | esi `main` | `git switch SAKA` → `gh pr create` |
| `git push` 403 | origin – ne tavo repo | `git remote -v` |
| `Could not resolve to a Repository` | repo neegzistuoja | sukurk iš šablono |
| `unary operator expected` | tuščias kintamasis be kabučių | `"$x"` |
| `unexpected end of file` | trūksta `fi` / `done` / `esac` | suskaičiuok poras |
| `unexpected token` prie `2` | `> 2>&1 /dev/null` | `2>&1 >/dev/null` |
| Kodas atrodo gerai, bet neveikia | Windows eilutės `\r` | `cat -A f.sh` (^M) → `sed -i 's/\r$//' f.sh` |
| `diegimas` skipped | nepavyko darbas iš `needs` | taisyk tą darbą |
| Darbas be žingsnių / YAML invalid | trūksta `steps:` arba žingsnis be `run`/`uses` | žr. skyrių 4 |

---

## 9. Prieš atiduodant (checklist)

- [ ] Pranešimai **raidė į raidę** kaip užduotyje, be papildomų `echo`.
- [ ] Instrukcija → `>&2`, `exit 2`; kodai patikrinti su `echo $?`.
- [ ] Testas: su sugadintu skriptu kodas `1`, su geru `0`.
- [ ] `chmod +x` visiems `.sh` ir tai užcommit'inta.
- [ ] Workflow: nėra `TODO`, abu `on` įvykiai, `needs` su ID, kiekvienas darbas turi `steps:`.
- [ ] `git status` švarus, `git log origin/SAKA` rodo paskutinį commit'ą.
- [ ] `gh run list` / `gh pr checks` – laukiamos spalvos.
- [ ] Jei reikėjo: PR sujungtas, `git switch main && git pull`.
