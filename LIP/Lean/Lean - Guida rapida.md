---
tags: [LIP, lean, cheatsheet]
fonti: "github.com/informatica-unica/pl-lean (PL01–PL08 + file Ex)"
---
# Lean 4: guida rapida

> [!abstract] In una riga
> Lean è sia un linguaggio **funzionale puro** (niente assegnamenti né loop: solo espressioni, `def`, ricorsione) sia un **proof assistant** (un teorema è un tipo, la sua dimostrazione è un termine di quel tipo).

Approfondimenti: [[higher-order functions]], cartella `Dimostrazioni/` ([[1.Basics]] → [[10. funext]]), elenco teoremi in [[definizione e teoremi usati]].

---

## 0. Ambiente e comandi

- Editor online: **live.lean-lang.org**. Cursore dentro una prova → l'**Infoview** mostra ipotesi e goal.
- Sottolineato rosso = errore (passaci sopra col mouse). Warning `sorry` = esercizio non finito (accettato lo stesso).
- `sorry` è un segnaposto: mettendoci il cursore sopra Lean mostra il tipo atteso.

```lean
#check e           -- tipo di e
#eval e            -- valuta e (tipi custom: servono `deriving Repr`)
#print nome        -- mostra la definizione
#print axioms thm  -- assiomi usati (es. Classical.choice)
set_option autoImplicit false   -- nomi non dichiarati = errore (a inizio file)
```

**Commenti**: `-- riga`, `/- blocco -/`.
**Organizzazione**: `section Nome ... end Nome`, `namespace Nome ... end Nome` (evita conflitti, es. ridefinire `Nat` dentro `namespace MyNat`).

**Unicode** (`\` + abbreviazione + spazio):

| scrivi                | ottieni   | scrivi         | ottieni   |
| --------------------- | --------- | -------------- | --------- |
| `\to`                 | `→`       | `\and` / `\or` | `∧` / `∨` |
| `\not`                | `¬`       | `\iff`         | `↔`       |
| `\forall` / `\exists` | `∀` / `∃` | `\<` `\>`      | `⟨ ⟩`     |
| `\times`              | `×`       | `\oplus`       | `⊕`       |
| `\comp`               | `∘`       | `\ne`          | `≠`       |
| `\in`                 | `∈`       | `\lambda`      | `λ`       |
| `\alpha`              | `α`       | `x\_1`         | `x₁`      |
| `\equiv`              | `≡`       | `\.`           | `·`       |

---

## 1. Definizioni, funzioni, espressioni

```lean
def theLightIsOn : Bool := true          -- costante (immutabile)

def andB (a b : Bool) : Bool := a && b   -- parametri prima del ":" tipo risultato
#eval andB true false                    -- applicazione: niente parentesi né virgole

def negLambda : Bool → Bool := fun b => !b   -- funzione anonima (anche `λ b => !b`)
#eval (fun b : Bool => !b) true
```

- **Frecce associano a destra**: `Nat → Nat → Nat` = `Nat → (Nat → Nat)`.
- **Applicazione associa a sinistra**: `addN 5 3` = `(addN 5) 3`.
- **Applicazione parziale**: `andB true : Bool → Bool`.
- `_` come nome di parametro inutilizzato: `fun _ => 1`.

**`if` è un'espressione**: `else` obbligatorio, rami dello stesso tipo.
```lean
#eval if true then 5 else 7
```

**`let`** (nome locale, non mutabile):
```lean
def alarm (armed door motion : Bool) : Bool :=
  let intrusion := door || motion
  armed && intrusion
```

---

## 2. Pattern matching e ricorsione

```lean
def negMatch (b : Bool) : Bool :=     -- forma con `match`
  match b with
  | true  => false
  | false => true

def andMatch : Bool → Bool → Bool     -- forma a equazioni (senza `match`), più argomenti
  | true,  b => b
  | false, _ => false                 -- `_` = wildcard
```

- Pattern provati **dall'alto verso il basso**; Lean verifica che siano **esaustivi**.
- Su `Nat`: `0`, `n + 1`, `n + 2` (= succ (succ n)), `_ + 1`. **Mai `1 + n`** nei pattern.

**Ricorsione strutturale**: la chiamata ricorsiva deve essere su un pezzo *più piccolo* dell'input (Lean rifiuta funzioni che potrebbero non terminare).
```lean
def addN (n m : Nat) : Nat :=
  match m with
  | 0      => n
  | m' + 1 => Nat.succ (addN n m')     -- ricorre sul 2° argomento

def eqN : Nat → Nat → Bool
  | 0,     0     => true
  | 0,     _ + 1 => false
  | _ + 1, 0     => false
  | n + 1, m + 1 => eqN n m
```

---

## 3. Tipi di base

### Bool
`true`, `false`; operatori `!a`, `a && b`, `a || b` (corto circuito). `x == y` = uguaglianza **booleana** (`BEq`).

### Nat
- Induttivo: `Nat.zero`, `Nat.succ n`. Zucchero: `0`, `n + 1`. Lean stampa `n.succ` o `n + 1`.
- Operatori built-in: `+ * / % ^`. `/` è divisione intera. **Sottrazione troncata**: `5 - 7 = 0`. Nessun overflow.
- `Int` per i negativi (`-3`).

### String
`"ciao"`.

### Definire un tipo induttivo
```lean
inductive BExp where
  | btrue  : BExp
  | bfalse : BExp
  | bifte  : BExp → BExp → BExp → BExp
  deriving Repr                       -- per poterlo stampare con #eval

def evalBExp : BExp → Bool
  | .btrue          => true           -- `.btrue` = `BExp.btrue` (tipo atteso noto)
  | .bfalse         => false
  | .bifte t0 t1 t2 => if evalBExp t0 then evalBExp t1 else evalBExp t2
```

---

## 4. Prodotti, Unit, somme, Option, structure

### Prodotto `A × B`
```lean
def p : Nat × Bool := (3, true)       -- = Prod.mk 3 true = ⟨3, true⟩
#eval p.1                             -- proiezioni .1 .2
def swap : Nat × Bool → Bool × Nat
  | (n, b) => (b, n)                  -- match: un solo ramo (un solo costruttore)
```
- Tuple = coppie annidate **a destra**: `(a, b, c)` = `(a, (b, c))`, quindi `(7,8,9).2.1 = 8`.
- `(A × B) × C` ≠ `A × (B × C)`.

### Unit
Un solo valore `() : Unit`. Tupla vuota, "nessuna informazione".

### Somma `A ⊕ B`
```lean
def x : Nat ⊕ Bool := .inl 1          -- Sum.inl / Sum.inr (serve l'annotazione di tipo)
def toNat : Nat ⊕ Bool → Nat
  | .inl n => n
  | .inr b => if b then 1 else 0
```
`.inl 1 ≠ .inr 1` anche in `Nat ⊕ Nat`: il tag conta.

### Option (funzioni parziali)
```lean
def pred? : Nat → Option Nat
  | 0     => none
  | n + 1 => some n
def getOrElse (d : Nat) : Option Nat → Nat
  | none   => d
  | some n => n
```
(Alternativa: `Nat ⊕ Unit`, con `.inr ()` come "errore".)

### Curry / uncurry
`Nat → Nat → Nat` (curried) ≅ `Nat × Nat → Nat` (uncurried).
```lean
def curryN (f : Nat × Nat → Nat) : Nat → Nat → Nat := fun a b => f (a, b)
```

### structure (prodotto con campi nominati)
```lean
structure Point where
  x : Nat
  y : Nat
  deriving Repr

def a : Point := { x := 3, y := 5 }
#eval a.x
def getX : Point → Nat
  | { x, y := _ } => x
def moveRight (p : Point) (dx : Nat) : Point := { p with x := p.x + dx }  -- copia + modifica
def Point.translate (p : Point) (dx dy : Nat) : Point := { x := p.x + dx, y := p.y + dy }
#eval a.translate 1 1                 -- dot notation (funzione nel namespace Point)
```

---

## 5. Polimorfismo

```lean
def idE (A : Type) (x : A) : A := x   -- tipo esplicito: idE Nat 5
def id' {A : Type} (x : A) : A := x   -- implicito {…}: Lean lo inferisce, id' 5
#eval @id' Nat 5                      -- `@` = passa gli impliciti a mano
def swapP {A B : Type} (p : A × B) : B × A := (p.2, p.1)
```
- Tipo di `idE`: `(A : Type) → A → A` (= `∀ A : Type, A → A`), **tipo dipendente**.
- **Parametricità**: con `{A : Type}` non puoi usare operazioni su `A` (`def bad {A} (x : A) : A := 0` fallisce).
- Se serve un'operazione: passala come argomento, oppure usa una **type class**:
  ```lean
  def contains {A : Type} [BEq A] (t : A) : List A → Bool
    | []      => false
    | x :: xs => x == t || contains t xs
  ```
- Universi: `Type : Type 1 : Type 2 …`; `universe u` e `{A : Type u}` per la massima generalità.
- A volte serve annotare: `([] : List Nat)`.

---

## 6. Liste

```lean
-- inductive List (A) | nil : List A | cons : A → List A → List A
example : [1, 2, 3] = 1 :: 2 :: 3 :: [] := rfl   -- [] e ::, stesso tipo per tutti gli elementi

def lengthL {A : Type} : List A → Nat
  | []      => 0
  | _ :: xs => 1 + lengthL xs

def mapL {A B : Type} (f : A → B) : List A → List B
  | []      => []
  | x :: xs => f x :: mapL f xs

def foldRightL {A B : Type} (f : A → B → B) (init : B) : List A → B
  | []      => init
  | x :: xs => f x (foldRightL f init xs)       -- f x₁ (f x₂ (… init))

def sumFold : List Nat → Nat := foldRightL Nat.add 0
```
- `decide (n > 2)` trasforma una proposizione decidibile in `Bool` (utile in `filter`, `map`).
- Appartenenza: `2 ∈ [1,5,2]` (Prop, prova con `trivial`).

---

## 7. Composizione e pipe

```lean
example : ((fun n : Nat => n + 1) ∘ (fun n => n * 2)) 5 = 11 := rfl  -- f ∘ g: prima g poi f
example : (doubleN <| squareN <| 3) = 18 := rfl     -- = doubleN (squareN 3)
example : (3 |> squareN |> doubleN) = 18 := rfl     -- = doubleN (squareN 3)
-- xs |> mapL f |> sumFold                          -- il valore in pipe diventa l'ULTIMO argomento
```
`|>` ha precedenza bassissima (anche di `=`): `(3 |> squareN) = 9` con le parentesi.

---

## 8. Proposizioni e Curry–Howard

`p : P` = "`p` è una prova di `P`". `theorem` solo per `Prop`, `def` per tutto. `example` = teorema senza nome.

| Logica | Tipi | Introduco (goal) | Uso (ipotesi) |
|---|---|---|---|
| `P → Q` | `A → B` | `fun p => …` / `intro p` | `h p` / `apply h` |
| `P ∧ Q` | `A × B` | `⟨p, q⟩` / `constructor` | `h.1`, `h.2` / `rcases h with ⟨p, q⟩` |
| `P ∨ Q` | `A ⊕ B` | `Or.inl p`, `.inr q` / `left`, `right` | `match h with …` / `rcases h with p \| q` |
| `True` | `Unit` | `True.intro` / `trivial` | (inutile) |
| `False` | `Empty` | (impossibile) | `False.elim h` / `cases h` |
| `¬P` = `P → False` | `A → Empty` | `intro p` (goal `False`) | `h p : False` |
| `P ↔ Q` | `(A→B)×(B→A)` | `⟨f, g⟩` / `constructor` | `h.mp`, `h.mpr` |
| `∀ x, P x` | `(x : A) → B x` | `fun x => …` / `intro x` | `h a : P a` |
| `∃ x, P x` | `(x : A) × B x` | `⟨a, pa⟩` / `exists a` | `rcases h with ⟨a, pa⟩` |
| `a = b` | tipo identità | `rfl` | `rw [h]`, `cases h` |

**Predicato** = funzione `A → Prop`:
```lean
def Even (n : Nat) : Prop := ∃ k, n = 2 * k
example : Even 42 := by exists 21
example : Even 8 := ⟨4, rfl⟩
```

**Quantificatori limitati**: `∀ x ∈ l, P x` = `∀ x, x ∈ l → P x`; `∃ x ∈ l, P x` = `∃ x, x ∈ l ∧ P x`.
Regola: **`∀` va con `→`, `∃` va con `∧`**.

**Notazioni custom**:
```lean
def DivDef (d n : Int) := ∃ k, n = d * k
infix:55 " | " => DivDef
notation a " ≡ " b " (mod " m ")" => CongrDef a b m
```

---

## 9. Tattiche: cheatsheet

Struttura: `theorem nome (args) (h : ipotesi) : enunciato := by` + tattiche indentate. Stato nell'Infoview: `ipotesi ⊢ goal`.

### Per forma del **goal**

| Goal | Tattica |
|---|---|
| uguaglianza vera per calcolo | `rfl` |
| `A → B` / `∀ x, …` | `intro x` (`intro a b h` più nomi) |
| coincide con un'ipotesi/termine `t` | `exact t` |
| `Q` e ho `t : P → Q` | `apply t` (nuovo goal `P`; con più premesse, un goal ciascuna) |
| `P ∧ Q` / `P ↔ Q` | `constructor` (due goal) |
| `P ∨ Q` | `left` / `right` |
| `∃ x, P x` | `exists a` (poi prova `P a` se `trivial` non basta) |
| `True`, `2 ∈ [1,2]` | `trivial` |
| `False` / qualsiasi, se ho `P` e `¬P` | `contradiction` |
| qualsiasi → `False` | `exfalso` |
| uguaglianza tra funzioni `f = g` | `funext x` (goal `f x = g x`) |
| aritmetica lineare su `Nat`/`Int` | `omega` (non conosce le tue `def`, es. `addN`) |
| semplificare | `simp`, `simp [f, h]` |

### Per forma dell'**ipotesi** / su variabili

| Situazione | Tattica |
|---|---|
| `h : a = b`, riscrivere nel goal | `rw [h]` (`rw [← h]` / `rw [<- h]` al contrario) |
| riscrivere in un'ipotesi | `rw [h] at h2` |
| srotolare una `def` | `rw [f]`, `unfold f`, `unfold f at h`, `simp [f] at h` |
| `b : Bool`, `n : Nat`, `s : A ⊕ B`, `p : A × B` | `cases x with \| c1 … => … \| c2 … => …` |
| `h : succ n = succ m` | `cases h` (unifica `n` e `m`) |
| `h : 0 = succ n`, `h : False`, `h : true = false` | `cases h` (zero casi → goal chiuso) |
| `h : P ∧ Q`, `h : ∃ x, P x`, coppie | `rcases h with ⟨a, b⟩` |
| `h : P ∨ Q`, somme | `rcases h with p \| q` |
| annidati | `rcases p with ⟨n, b \| m⟩`, `rcases h with ⟨x, ⟨h1, h2⟩⟩` |
| analisi per casi su un'espressione, ricordandola | `cases h1 : f n with …` (ottieni `h1 : f n = …`) |
| casi su una proposizione | `by_cases h : x = a` (goal con `h` e con `¬h`) |
| fatto intermedio | `have h : P := by …` oppure `have h : P := termine` |
| proprietà su tutti i `Nat`/liste/alberi | `induction n with …` (vedi §10) |

### Combinatori
- `·` (o `.`) per focalizzarsi su un goal alla volta dopo `constructor`/`cases`/`rcases`.
- `t1 <;> t2`: applica `t2` a tutti i goal generati da `t1` (`cases a <;> cases b <;> rfl`).
- `rw [h1, h2, h3]`: più riscritture in fila; `rw` prova `rfl` alla fine da solo.

### Esempi
```lean
theorem eq_trans (a b c : Nat) (h1 : a = b) (h2 : b = c) : a = c := by
  rw [h1]
  exact h2

theorem andB_comm (a b : Bool) : andB a b = andB b a := by
  cases a <;> cases b <;> rfl

theorem or_swap {P Q : Prop} : P ∨ Q → Q ∨ P := by
  intro h
  rcases h with p | q
  · right; exact p
  · left;  exact q

theorem exists_mono {A : Type} {P Q : A → Prop} :
    (∀ x, P x → Q x) → (∃ x, P x) → ∃ x, Q x := by
  intro f h
  rcases h with ⟨a, pa⟩
  exists a
  exact f a pa

theorem partial_sum_comm (f1 f2 : Nat → Nat ⊕ Unit) (n : Nat) :
    partial_sum f1 f2 n = partial_sum f2 f1 n := by
  cases h1 : f1 n with
  | inl r1 => cases h2 : f2 n with
    | inl r2 => simp [partial_sum, h1, h2]; rw [Nat.add_comm]
    | inr _  => simp [partial_sum, h1, h2]
  | inr _ => cases h2 : f2 n with
    | _ => simp [partial_sum, h1, h2]
```

---

## 10. Induzione

Stessa forma della definizione ricorsiva: caso base ↔ caso base, chiamata ricorsiva ↔ ipotesi induttiva `ih`.

```lean
theorem zero_addN (n : Nat) : addN 0 n = n := by
  induction n with
  | zero => rfl
  | succ n' ih =>
      rw [addN_succ_right, ih]

theorem appendL_nil_right {A : Type} (xs : List A) : appendL xs [] = xs := by
  induction xs with
  | nil => rfl
  | cons x xs ih => rw [appendL, ih]

theorem dual_inv (t : BExp) : dualBExp (dualBExp t) = t := by
  induction t with
  | btrue  => rfl
  | bfalse => rfl
  | bifte t0 t1 t2 ih0 ih1 ih2 =>      -- un'ih per ogni sotto-albero
      rw [dualBExp, dualBExp, ih0, ih1, ih2]
```

- **Su quale variabile?** Quella su cui la definizione bloccata fa ricorsione (`addN` → 2° argomento).
- `rfl` fallisce su `addN 0 n = n` (`n` ignoto) ma riesce su `addN n 0 = n`.
- **`generalizing`**: se l'ih serve per *ogni* valore di un'altra variabile già introdotta:
  ```lean
  theorem leN_succ_right (a b : Nat) : leN a b = true → leN a (b + 1) = true := by
    intro h
    induction a generalizing b with
    | zero => rfl
    | succ a' ih => cases b with
      | zero => cases h
      | succ b' =>
        rw [leN]; rw [leN] at h
        exact ih b' h                  -- ih : ∀ b, leN a' b = true → …
  ```

---

## 11. Term mode (prove come programmi)

Ogni prova tattica costruisce un termine (`#print thm` per vederlo). Corrispondenza: `intro x` ↔ `fun x =>`, `exact h` ↔ `h`, `apply f` ↔ `f ?`.

```lean
theorem k_term   {P Q : Prop} : P → Q → P := fun p _ => p
theorem imp_trans {P Q R : Prop} : (P → Q) → (Q → R) → P → R := fun f g p => g (f p)
theorem and_swap {P Q : Prop} : P ∧ Q → Q ∧ P := fun ⟨p, q⟩ => ⟨q, p⟩
theorem or_swap' {P Q : Prop} : P ∨ Q → Q ∨ P := fun s => match s with
  | .inl p => .inr p
  | .inr q => .inl q
theorem explosion {P Q : Prop} : P → ¬P → Q := fun p np => False.elim (np p)
theorem exists_five : ∃ n : Nat, n + 2 = 5 := ⟨3, rfl⟩
theorem forall_nil {A : Type} {P : A → Prop} : ∀ x ∈ ([] : List A), P x :=
  fun _ hx => nomatch hx              -- nessun caso possibile
```
- `⟨…⟩` = costruttore anonimo, per tipi con **un solo** costruttore (`×`, `∧`, `∃`, `↔`, structure).
- **Proof irrelevance**: due prove della stessa `Prop` sono uguali.

---

## 12. Logica classica

Non dimostrabili costruttivamente: `P ∨ ¬P`, `¬¬P → P`, `¬(P ∧ Q) → ¬P ∨ ¬Q`, `(¬∀ x, P x) → ∃ x, ¬P x`.
Test pratico: *riesco a scrivere un programma totale di quel tipo?* (`∀x, P x ∨ Q x → (∀x, P x) ∨ (∀x, Q x)`: no).

```lean
theorem dne {P : Prop} : ¬¬P → P := by
  intro h
  rcases Classical.em P with p | np    -- Classical.em : ∀ P, P ∨ ¬P
  · exact p
  · exfalso; exact h np
-- anche: apply Classical.byContradiction; intro hneg   (goal: False)
```

**Confutare una congettura** `¬ ∀ x, P x`: `intro h`, istanzia `h` su un controesempio, arriva a un'uguaglianza impossibile e chiudi con `cases`.
```lean
example : ¬ (∀ b : Bool, b = true) := by
  intro h
  have hf : false = true := h false
  cases hf
```

---

## 13. Tipi dipendenti (dati)

```lean
abbrev Choice : Bool → Type          -- funzione che restituisce un tipo
  | true  => Nat
  | false => String
def pick : (b : Bool) → Choice b     -- Π-type: il tipo del risultato dipende da b
  | true  => 42
  | false => "forty-two"
def pp : (b : Bool) × Choice b := ⟨true, 42⟩      -- Σ-type
def sqrt4 : {n : Nat // n * n = 4} := ⟨2, rfl⟩   -- subtype: testimone come dato
#eval sqrt4.val                                  -- 2   (.property = la prova)
```
Da una prova di `∃` **non** si estrae il testimone come dato: per questo serve il subtype.
`(x : Nat) → Bool` è proprio `Nat → Bool`.

---

## 14. Errori tipici

- `rfl` fallisce se il calcolo è bloccato su una variabile → `cases` / `induction`.
- `n + 1 = 1 + n` non vale per `rfl` → `omega` o lemmi (`Nat.add_comm`).
- `rw` fallisce se il lato sinistro di `h` non compare *letteralmente* nel goal.
- `apply t` fallisce se la conclusione di `t` non coincide con il goal.
- Ipotesi troppo specifica nell'induzione → ometti l'`intro`, oppure usa `generalizing`.
- Parametri prima dei `:` sono già nel contesto (niente `intro`); `∀`/`→` dopo i `:` richiedono `intro`.
- `=` (Prop) e `==` (Bool) sono cose diverse; `decide` passa da `Prop` decidibile a `Bool`.
- `.inl`/`.inr`/`[]` senza tipo atteso → aggiungi un'annotazione `(… : Nat ⊕ Bool)`.
