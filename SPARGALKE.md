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

### Skaičiuotuvas: funkcijos + source + case (patikrinta, veikia)

`lib/formules.sh`:
```bash
sum()      { echo $(( "$1" + "$2" )); }
subtract() { echo $(( "$1" - "$2" )); }
multiply() { local mult=$(( "$1" * "$2" )); echo "$mult"; }
divide() {
    if [[ "$2" -eq 0 ]]; then          # -eq, NE == (kitaip "00" praslysta)
        echo "Dalyba 0 negalima" >&2
        exit 2                         # exit funkcijoje baigia VISĄ skriptą
    fi
    echo $(( "$1" / "$2" ))            # tik sveikieji: 7/2 = 3
}
```

`calc.sh`:
```bash
#!/usr/bin/env bash
source "$(dirname "$0")/lib/formules.sh" || exit 1    # source – funkcijos į ŠĮ bash'ą

if [[ $# -ne 3 ]]; then
    echo "Naudojimas: $0 <sum|sub|mult|div> <num> <num>" >&2
    exit 2
fi

pasirinkimas="$1"
shift                                      # lieka tik skaičiai

for num in "$@"; do
    if ! [[ "$num" =~ ^-?[0-9]+$ ]]; then  # ! – klaida, kai NETINKA
        echo "Skaicius nera sveikas: $num" >&2
        exit 2
    fi
done

case "$pasirinkimas" in
    sum)  sum "$@" ;;
    sub)  subtract "$@" ;;
    mult) multiply "$@" ;;
    div)  divide "$@" ;;
    *)    echo "Naudojimas: $0 <sum|sub|mult|div> <num> <num>" >&2
          exit 2 ;;
esac
```
`sum 3 4` → 7 · `div 7 2` → 3 · `div 5 0` → klaida, 2 · `sum a b` → klaida, 2 · `pow 2 3` → instrukcija, 2.

- `local x` – tik funkcijoje · `return N` – iš funkcijos · `exit N` – iš viso skripto.
- `./lib/formules.sh` (be `source`) paleistų atskirai – funkcijos dingtų.
- Derinimas: `set -x`; `PS4="[debug] "` pakeičia `+` priešdėlį.

### cut / tr
```bash
echo "$PATH" | cut -d ":" -f 1        # 1-as laukas
echo "$PATH" | cut -d ":" -f 1-3      # 1–3 (sujungti dvitaškiu)
echo "$PATH" | cut -d ":" -f -3       # nuo pradžios iki 3
echo "$PATH" | tr ":" "\n"            # kiekvienas kelias atskiroje eilutėje
echo "$PATH" | tr ":" "\n" | wc -l    # kiek kelių
```

---

## 3. Testo šablonas (mano stilius: paleisti → KODAS=$? → if)

Kiekviena patikra: **paleisti skriptą → pasiimti kodą ar tekstą → `if` → PASS arba FAIL + 1**.
`exit` – **tik pačiame gale**. Kiekviena patikra tikrina **VIENĄ** dalyką.

```bash
#!/usr/bin/env bash

s=./oras.sh            # <-- KEISTI: tikrinamas skriptas (kelias nuo aplanko, kuriame leidi)

PASS=0
FAIL=0

# 1) TEKSTAS – ar išveda tai, ko laukiam
GAUTA=$("$s" 15)
if [[ "$GAUTA" == "Vėsu" ]]; then
        echo "✅ 15: $GAUTA"
        PASS=$((PASS + 1))
else
        echo "❌ 15: laukta Vėsu, gauta $GAUTA"
        FAIL=$((FAIL + 1))
fi

# 2) KODAS 0 – su geru argumentu turi pavykti
"$s" 20 > /dev/null 2>&1
KODAS=$?
if [[ "$KODAS" -eq 0 ]]; then
        echo "✅ su geru argumentu kodas 0"
        PASS=$((PASS + 1))
else
        echo "❌ su geru argumentu kodas $KODAS"
        FAIL=$((FAIL + 1))
fi

# 3) KODAS 2 – be argumento turi būti naudojimo klaida
"$s" > /dev/null 2>&1
KODAS=$?
if [[ "$KODAS" -eq 2 ]]; then
        echo "✅ be argumento kodas 2"
        PASS=$((PASS + 1))
else
        echo "❌ be argumento laukta 2, gauta $KODAS"
        FAIL=$((FAIL + 1))
fi

# 4) NAUDOJIMAS – instrukcija rodoma (2>&1 pagauna ir stderr)
OUT=$("$s" 2>&1)
if [[ "$OUT" == Naudojimas* ]]; then        # * be kabučių = „prasideda“
        echo "✅ naudojimas veikia"
        PASS=$((PASS + 1))
else
        echo "❌ naudojimas neveikia: [$OUT]"
        FAIL=$((FAIL + 1))
fi

# --- PABAIGA ---
echo "islaikyta $PASS/$((PASS + FAIL))"

if [[ $FAIL -eq 0 ]]; then
        echo "Ribų patikros pavyko"         # sėkmės pranešimas TIK čia (jei užduotis jo prašo)
        exit 0
else
        exit 1                              # => CI raudonas
fi
```

**Kurią patikrą imti** (keiti tik paleidimo eilutę ir sąlygą):

| Užduotis sako | Paleidimas | Sąlyga |
|---|---|---|
| „turi išvesti X“ | `GAUTA=$("$s" arg)` | `[[ "$GAUTA" == "X" ]]` |
| „turi pavykti“ | `"$s" arg > /dev/null 2>&1; KODAS=$?` | `[[ "$KODAS" -eq 0 ]]` |
| „turi grąžinti 1 / 2“ | tas pats | `-eq 1` / `-eq 2` |
| „rodo naudojimo instrukciją“ | `OUT=$("$s" 2>&1)` | `[[ "$OUT" == Naudojimas* ]]` |
| „instrukcija eina į **stderr**“ | `OUT=$("$s" 2>&1 >/dev/null)` | `[[ "$OUT" == Naudojimas* ]]` |
| „stdout tuščias“ | `OUT=$("$s" 2>/dev/null)` | `[[ -z "$OUT" ]]` |
| „sukuria failą“ | `"$s" arg > /dev/null` | `[[ -f failas.txt ]]` |
| „faile yra eilutė“ | `"$s" arg > /dev/null` | `grep -q "tekstas" failas.txt` |

⚠️ **Argumentų skaičius turi būti teisingas!** „Neegzistuojančio aplanko“ patikrai – `"$s" nera a.txt b.txt` (3 argumentai).
Su 1 argumentu suveiktų naudojimo instrukcija, ir testas praeitų dėl kitos priežasties.

Dėstytojo užrašymas `KODAS=0` → `"$s" 2>/dev/null || KODAS=$?` daro **tą patį** kaip `"$s" ...; KODAS=$?`.
Jei užduotyje / užuominoje parašyta būtent taip – rašyk taip. (`||` reikalingas tik jei teste yra `set -e`.)

Patikrinti testą: `./testas.sh; echo $?` – su **sugadintu** skriptu turi būti ❌ ir `1`, su geru – visi ✅ ir `0`.
Derinimas: `bash -x ./testas.sh` (rodo kiekvieną komandą su reikšmėmis).

### Pavyzdys: mano `projekto-patikra-testas.sh` (veikė)

```bash
#!/usr/bin/env bash

s=./projekto-patikra.sh

PASS=0
FAIL=0

# aplankas ir abu failai yra -> laukiam 0
"$s" projektas config.txt README.md > /dev/null
KODAS=$?
if [[ "$KODAS" -eq 0 ]]; then
        echo "✅ failo ir aplanko patikrinimas sekmingas"
        PASS=$((PASS + 1))
else
        echo "❌ failo ir aplanko patikrinimas nesekmingas"
        FAIL=$((FAIL + 1))
fi

# aplanko nėra (3 argumentai!) -> laukiam 1
"$s" nera config.txt README.md > /dev/null
KODAS=$?
if [[ "$KODAS" -eq 1 ]]; then
        echo "✅ neegzistuojancio aplanko patikra veikia"
        PASS=$((PASS + 1))
else
        echo "❌ neegzistuojancio aplanko patikra neveikia"
        FAIL=$((FAIL + 1))
fi

# per mažai argumentų -> naudojimo instrukcija
OUT=$("$s" projekta 2>&1)
if [[ "$OUT" == Naudojimas* ]]; then
        echo "✅ naudojimas veikia"
        PASS=$((PASS + 1))
else
        echo "❌ naudojimas neegzistuoja"
        FAIL=$((FAIL + 1))
fi

echo "islaikyta $PASS/$((PASS + FAIL))"

if [[ $FAIL -eq 0 ]]; then
        exit 0
else
        exit 1
fi
```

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


### Mano išspręsti workflow pavyzdžiai

**A) Vienas darbas, keli testai skirtinguose aplankuose** (`ci-uzduotys.yml`) – žingsniai vyksta **iš eilės**, nepavykus vienam, kiti nebevykdomi:

```yaml
name: ci-vaisiai
on: push

jobs:
  patikros:
    runs-on: ubuntu-latest
    steps:
      - name: Parsisiusti repozitorija
        uses: actions/checkout@v6
      - name: Paleisti prekes-testas skripta
        run: ./prekes-testas.sh
        working-directory: failai/prekes
      - name: Paleisti vaisiai-testas skripta
        run: ./vaisiai-testas.sh
        working-directory: failai/vaisiai
```

**B) Keli darbai lygiagrečiai + vienas laukia visų** (`uzduotys.yml`):

```yaml
name: Uzduotys
on: push

jobs:
  task1:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Task 1"
  task2:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Task 2"
  task3:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Task 3"
  diegimas:
    needs: [task1, task2, task3]
    runs-on: ubuntu-latest
    steps:
      - run: echo "Diegimas"
```

| Noriu | Kaip |
|---|---|
| testai vienas po kito, viename darbe | A: keli `- name/run` po vienu `steps:` |
| testai atskirai, kiekvienas savo ✓/X | B: atskiri darbai (kiekvienam savo `checkout`!) |
| vienas darbas laukia kitų | `needs: [id1, id2]` |
| ir per PR | `on:` → `push:` ir `pull_request:` (kaip skyriuje 4 viršuje) |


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
gh run view --verbose              # pasirinkti iš sąrašo, visi žingsniai su ✓/X, anotacijos
gh run view <ID> --log | grep "Paleisti"   # tik vieno žingsnio eilutės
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

| Bash parinktis | Ką daro |
|---|---|
| `bash -c 'komandos'` | paleidžia komandas iš eilutės (mini skriptas); po jo `a b` → `$0`=a, `$1`=b |
| `bash -n f.sh` | tik tikrina sintaksę, **nepaleidžia** (randa trūkstamą `fi`) |
| `bash -x f.sh` / `set -x` | rodo kiekvieną komandą su `+` ir tikromis reikšmėmis (derinimas) |
| `bash -e` / `set -e` | sustoja prie pirmos klaidos (bet ne `if`, `\|\|`, `&&`, `!` viduje) |
| `bash -u` / `set -u` | nenustatytas kintamasis = klaida |
| `set -o pipefail` | vamzdis nepavyksta, jei nepavyko bet kuri jo dalis |
| `set -euo pipefail` | „griežtas režimas“ – visi trys kartu |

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
