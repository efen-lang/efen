# Trust points in the efen documents: audit against rulings 37-38 (2026-11-28)

Audit line T of work block S115 (coordinated work on efen and amber). The plan for the rewrite, not the rewrite: no document is edited until the coordinator
accepts this plan, and ruling 38 holds the list it names (conditions.md:431, simd.md:191, glossary.md:104,
memory-rules.md:322, certification.md, layout/README.md:84-91) until a design note on `@asm` and on how an
`@abi(c)` function's `model` stands for its body exists. `docs/efen/memory/**` belongs to line M, the parallel line rewriting the memory documents under ruling 37 (branch `memory-s115`);
its places are listed here, not rewritten.

Line numbers are from `claude/busy-thompson-3r5bnv` at 596e7eb.

## 1. The rule

From amber `dev/plans/edmond-rulings-2026-11-28.md`, rulings 36 (Q8), 37 and 38:

- Every line of code is proved. `assume` is the only line the compiler takes on faith.
- `layout` code, the allocator included, is proved whole; a cast the compiler cannot prove does not compile. Where
  the mechanism is not built yet, the line is unproved for now, never trusted by design.
- `@asm` is proved: the assembly is parsed and FLOW goes through it.
- An `@abi(c)` function without a body is proved by neither code nor faith: its `model` (models.md «Модель
  `model`», foreign.md:376, :456, :608) is what FLOW reads in place of the body. The checking build compares the
  C side's behaviour with the model where it can.
- Plugins are not a trust point. Certification is a separate matter, not tied to checking code.

Three statuses follow, and the rewrite uses these words: **proved** (by code, by FLOW or a solver);
**stands by its model** (a body-less foreign function, read through its `model`, `requires`, `ensures`, rights and
effects); **taken on faith** (`assume` only). A fourth, **unproved for now**, marks a line whose proving mechanism
is not built yet (ruling 29's outcomes); it is a state of the compiler, not of the language.

## 2. Classified list

(a) agrees with the rule; (b) contradicts it and must change; (c) unclear, a question in section 6.
"Proposed rewrite" says what the Russian text will say; the Russian is written after the plan is accepted.

### 2.1. The trust list itself

| Place | Says now | Class | Proposed rewrite |
|---|---|---|---|
| conditions.md:431-435 | `ensures` of body-less `@abi(c)`, `@asm` and `@intrinsic` taken on faith, any package may write them, each enters the trust list | b | `@asm` is proved like any body (its instructions are parsed); a body-less `@abi(c)` stands by its `model` and conditions, which FLOW reads in place of the body; `@intrinsic` by section 3. No trust list here; link to `assume`. Held by ruling 38 until the design note. |
| conditions.md:894-895 | `assume` is a trust point "like `@asm`", package becomes a risk | b | `assume` is the only line taken on faith; drop "like `@asm`". The risk wording follows Q1. |
| conditions.md:862 (heading) | «`assume`: факт без доказательства» | a | Keep. |
| conditions.md:977-979 | a source of facts is "the value of a function the build believes (`@asm`, C function)"; `--unproved` keeps `checked` and trust places | b | `@asm` leaves (proved); a C function's value is "the value of a foreign function read through its model"; trust places become `assume` lines (and, per Q1, model-standing places as their own kind). |
| glossary.md:15 `assume / факт на веру` | | a | Keep. |
| glossary.md:104 Точка доверия | six kinds: `assume`, `@asm` result, body-less declaration, address cast, `@abi(c)` with body, `thread var own T` | b | One kind: the `assume` line. Add a row «Модель внешней функции» (stands by its model). Held by ruling 38. |
| glossary.md:51 Freezable | the line is a trust point | c | Follows Q7. |
| glossary.md:133 Risk package | `@asm`, `@platform`, `@abi(c)`, C function, `thread var`, address cast | b | Per Q1: a package with an `assume` line. |
| models.md:18 | `@asm`, `@intrinsic`, binary-package functions listed among body-less externals that carry a model | b / c | `@asm` has a body (its instructions) and is proved; a model on it is an ordinary model checked against the body. `@intrinsic` per section 3. A binary package's function: Q10. |
| models.md:38-41 | the compiler "believes" a body-less function's model like `ensures`; it enters the trust list | b | FLOW reads the model in place of the absent body; the function stands by its model; the checking build compares the C side with it. Not on any trust list. |
| types/simd.md:191-192 | `@intrinsic` on the trust list with `@abi(c)` and `@asm` | b | Section 3. Held by ruling 38. |
| types/simd.md:19 vs conditions.md:434 | std and runtime only vs any package | b | Contradiction between the two texts today; settled by section 3 (std only). |
| types/simd.md:197 | open item: the form of `ensures` for an intrinsic | b | Closed by section 3: the intrinsic stands by its `model`, `requires`, `ensures`. |
| types/simd.md:200 | open item: system inserts are named only by std, the runtime needs `@asm` and vectors for `CpuFeatures`; links «кому доступно доверие» | b | Since `@asm` is proved and no package is trusted by name, the first half of the item closes; the vector half is Q2. Retarget the link. |
| diagnostic-groups.md:193-198 group `Trust`, `efen.trust` | risk package: `@asm`, `@platform`, `@abi(c)`, C function, `thread var`, address cast | b | Per Q1: the notice names `assume` lines only. |
| memory/system.md:262-264 | a planned list of packages the build trusts; a risk package outside it becomes an error | b | Goes: no package is trusted by name; faith is an `assume` line, which Q1's notice reports. Line M's file. |
| memory/system.md:227-265 «Кому доступно доверие», the table at :251-256 (binary package included), the `trust` line of `efen proofs` | | b | Line M's file. Content needed from this plan: the six kinds shrink to `assume`; body-less foreign functions move to a "stands by its model" row; `@asm` and `@platform` leave the list (both have bodies that are proved). |
| memory/system.md:67-93 «Условия результата вставки» ("the compiler does not read the instructions") | | b | Line M's file; ruling 38: the instructions are parsed and FLOW goes through them; `ensures` of `@asm` is proved from the body. Needs the `@asm` design note. |
| memory/layout/README.md:84-92 | six kinds of trust point | b | Line M's file; held by ruling 38. |
| memory/memory-rules.md:319 | an unproved index is accepted only after `assume` | a | Keep. |
| memory/memory-rules.md:322, :338, :340 | six kinds; address cast is a trust point; fact labels include "trust point" | b | Line M's file; held by ruling 38 (:322); :338 is ruling 37's. |

### 2.2. Other things now called trust points

| Place | Says now | Class | Proposed rewrite |
|---|---|---|---|
| memory/system.md:236-245 `@platform` in the risk notice example | `@platform` implementation is believed | b (derived, not named by a ruling) | `@platform` selects an implementation; each implementation has a body and is proved (system.md:136 already says "the compiler checks each implementation"); the constants are checked against the C header (foreign.md:652 «Сверка с заголовком»). Not a trust point. Line M's file. |
| memory/system.md:172-177, memory/layout/threads.md:49-53 | `@abi(c)` with a body: "C calls it on this context's thread, not concurrently", the declaration is a trust point | b; mechanism Q3 | Proposed: the assumption is part of the declaration of the foreign caller, as a model is of the foreign callee: the body is proved, the calling convention (`shared` or not) stands by the declaration, and the checking build stops on a concurrent entry. |
| foreign.md:611-622, :628 effect promises in a declaration block header, messages marked «(на веру)» | | b | The header's `without Waiting`, `in`, `nocontext` are part of the body-less function's declaration, read like its model. Mark «(по объявлению)» instead of «(на веру)». |
| foreign.md:456 «Модели без тела компилятор верит, как `ensures`» | | b (wording) | "The model stands in place of the absent body; FLOW reads it as facts." Ruling 38 cites this place as the definition, so only the verb changes. |
| foreign.md:717-722 «Доверие и проверочная сборка» | C declaration believed "like `@asm` conditions" | b | Rename the section «Модели и проверочная сборка» and fix its links (foreign.md:21, memory/checking-build.md:63, memory/system.md:260). The declaration stands by its model; `@asm` is proved, so the comparison goes. The checking build part (:729-760) agrees and stays. |
| foreign.md:727 `Pointer.trusted` exists nowhere | | a | Keep; retarget the link. |
| shared.md:675-678 waiting effects of runtime/platform methods "a trusted place like `@asm` conditions" | | b | Waiting is declared only on body-less foreign functions (stands by the declaration); a method with a body gets its effect from its summary. Drop "like `@asm`". |
| shared.md:784-788 C function `Blocking` by default, `without Waiting` "promise is trusted" | | b | "The promise is part of the declaration and stands with its model." |
| shared.md:270-273, :1225, :1241 «доверенные состояния» (`Mutex.Held` declared only by runtime or std; two open items on the form of marking such a state) | | c | Q6. The restriction on who declares the state agrees with the rule; whether the lock code that enters the state is proved (atomics, `@asm`) or "unproved for now" needs a word. |
| classes.md:743-753, memory/system.md:258-260, dev/memory-rules B-369 `Self(raw:)` acceptance: each call is a trust point of the caller's package | | b; mechanism Q4 | Proposed: a raw value is accepted when its origin is proved: the result of a body-less foreign function whose model gives the caller ownership. `File.adopt(raw: 3)` on a literal does not compile; an inherited descriptor comes through a foreign function (a runtime call that hands out descriptor 3 with its model). The checking build's table of handed-out descriptors stays. |
| classes.md:474-480, disposable.md:242-246, context-and-effects.md:597-601 `thread var x: own T` with a non-`ImplicitlyDestroyable` value | a trust point | b; mechanism Q5 | Proposed: an error at the write; a value that needs releasing at thread end is held in the thread context whose exit code releases it, which FLOW proves. |
| immutability.md:184-188, runtime/built-in-contracts.md:186-188, immutability.md:66, :79 `conforms Freezable` on a class over an external value | unchecked, a trust point | b; mechanism Q7 | Proposed: the line is checked against the declarations of the class's foreign methods: every method with `read self` declares that it writes nothing behind the value; a method without such a declaration makes the line an error. Rows :66 and :79 read "without the line" instead of "without the trust line". |
| memory/pointer.md:89-90, :522-528, :564-571, :857-860, :873-878, :916-919, :963, :972; memory/layout/pointers.md:277-309; memory/layout/operations.md:468, :575-576, :630; memory/layout/owners.md:290; memory/layout/lifetime.md:306, :325; memory/layout/declaration.md:616; memory/layout-algorithm.md:271-281, :316, :490, :527, :545, :659 | address and slot casts, the free-block cast, `Pool` in a thread field, C memory, all trust points | b | Line M (ruling 37). Not touched here. layout-algorithm.md:545, :659 "C code: trust point: result condition, `model`" become "stands by its model". declaration.md:616 (`assume` before an unproved index) agrees. |
| memory/checking-build.md:27, :34, :186-196, :235; compilation-modes.md:284; memory/index.md:46 «границы доверия» | the checking build checks at trust boundaries | b (wording) | "At the boundary with foreign code": the checking build checks foreign functions against their models and the values that cross. Line M's files except compilation-modes.md:284. |
| memory/layout/functions.md:281, memory/layout/extension.md:391 | `efen proofs` prints trust points | b | Follows Q1. Line M. |
| memory/layout/invariants.md:24 invariant holds "without proof" on entry to a non-private function | | a | Proved at every exit and on construction; "without proof" there means "assumed at entry because proved at every exit". Wording only, line M. |

### 2.3. Plugins and certification

| Place | Says now | Class | Proposed rewrite |
|---|---|---|---|
| certification.md:5-12 | plugins the compiler cannot check are "taken on faith"; "my program is proved except entries marked «на вере»" | b | Section 4: certification vouches for tools that build the program (the compiler, a code-generation target, a post-sealing pass, a solver). It says nothing about whether a line of the program is proved. The summary line separates the two counts. |
| certification.md:21-27 proof vs certificate | | a | Keep: it is the separation already. |
| certification.md:31-46 "what stays on faith": solver, post-sealing pass, own target, language plugin | | b; solver Q11 | Retitle as what the build relies on as a tool. The pinned Z3 answer without a checkable proof: Q11 (recommended: a tool the build relies on, like the compiler, status "proved by Z3 (z3 5.3.3.0, hash …)"). |
| certification.md:186-205 registry statuses «на вере, ручаются…», «на вере, без сертификата»; certification.md:5 `amber trust` | | b | Statuses of a property: proved by FLOW, proved by a checked proof, proved by a solver (version), unproved (checked at run time), violated, taken on faith (`assume`). Tool provenance (which uncertified or certified tool touched the function) is a separate field `on`, printed by `amber trust` as its own block. |
| compile-time/plugins.md:55-66 «Ядро доверия» | the compiler trusts only its core; hidden parameters of a language plugin are not seen by ownership and effects | b / c | The core proves; tools are certified. Hidden parameters: Q8. |
| compile-time/plugins.md:171-199 verifiable and trusted plugins; the boundary | generating `@asm`, a body-less `@abi(c)`, `assume`, a disabled check, an own HIR node kind makes a plugin trusted | b | Under ruling 38 generated `@asm` is proved and a generated body-less `@abi(c)` stands by its model, as written ones do; both leave the boundary list. Generating `assume` or a disabled check stays outside the boundary: faith must have a line of the user's text. Rename "trusted plugin" to "certified plugin" (a tool) and say it changes no proof status. |
| compile-time/plugins.md:71 "trusted plugins after sealing" | | b (wording) | "certified plugins after sealing". |
| compile-time/plugins.md:238-247 provenance report; `amber trust` lists «доверенные формы (`@asm`, `@abi(c)`)» | | b | List `assume` lines and model-standing foreign functions; `@asm` leaves. |
| compile-time/plugins.md:259-260 | | a (wording) | "Code generation is touched only by certified plugins." |
| compile-time/compiler-plugins.md:5-6, :29-34, :47, :51, :223, :302-311, :324 | G (post-sealing) is "trusted"; registry status «на вере» | b | Same as certification.md: G is a certified tool; the registry statuses lose «на вере» except `assume`. |
| compile-time/index.md:33-35 a plugin introducing its own HIR node kind is trusted | | c | Q8 (same root: code FLOW does not see). |
| compile-time/README.md:16 «ядро доверия» | | b (wording) | «ядро проверки». |
| philosophy.md:101-104 what the core cannot recheck is taken on faith and needs a certificate | | b | "A plugin either produces code the core proves, or is a tool of the build that a certificate vouches for; certification does not make a line of the program proved." |
| README.md:35 Сертификация: "who vouches for plugins the compiler cannot check" | | b (wording) | "Who vouches for the tools of the build: plugins, targets, solvers." |
| build-config.md:326, :416-420 section `trust`: "rules by which the build accepts plugins on faith" | | b (wording) | "certification centres and the rules by which the build accepts a tool". The section name `trust` may stay (Q9). |
| build-config.md:325, :376-380 `distrust` | | a | Unrelated: which reasoning removes run-time checks. |
| signing.md, packages.md:204-207 `trust: required` | | a | Authorship of a library (supply chain), not proving. Keep. |

### 2.3a. Links

The anchor «кому-доступно-доверие» (memory/system.md) is linked from conditions.md:432, :895, classes.md:480,
:746, disposable.md:245, models.md:39, simd.md:200, diagnostic-groups.md:197 and others; «доверие-и-проверочная-сборка»
from foreign.md:21, memory/checking-build.md:63, memory/system.md:260. When line M renames the system.md section,
every link is retargeted in the same commit; `grep -rn "кому-доступно-доверие\|доверие-и-проверочная" docs` lists them.

### 2.4. `dev/memory-rules` (the rules index)

The index restates the docs; each row follows its source when the source changes.

| Rows | Class |
|---|---|
| C-52 (model believed), C-123 (trusted: `assume`, `@asm`, C function), C-132, C-194, C-245, C-341, C-442, C-468 | b, follow 2.1 |
| C-160, C-185, C-223, C-583, C-706, C-802, C-803 (address casts, "error except trust points", checking build's promise table) | b, follow line M (ruling 37) |
| C-634 (the cast back "only in `@trusted`": on faith in a normal build) | b: `@trusted` exists in no document today; the row is stale and follows pointer.md after line M |
| B-369 (`Self(raw:)`) | c, follows Q4 |
| D-40 (trusted states) | c, follows Q6 |
| D-82, D-234 (C declaration believed) | b, "stands by its declaration and model" |
| D-121, D-123, D-145, D-340 (`Freezable`) | c, follows Q7 |
| D-235 (`Pointer.trusted` nowhere) | a |
| D-332 (trust point definition) | b, follows glossary.md:104 |
| A-105, A-462, B-179, C-268, C-269, C-409, C-517, D-37, D-111, D-175, D-179, D-261 | a: "without proof" there means "an error" or "checked at run time" |

### 2.5. Matches that are not trust points

"без доказательства" meaning "checked at run time" or "an error" (access-regions.md:183, :1369; ownership.md:135;
collections.md:253; lang-roles.md:73; generators.md:233; tests/tests.md:200; foreign.md:224; extension.md:259;
operations.md:426, :644; declaration.md:127), "trusted source" for authentication
(value-parameterized-types.md:112), "accepted risk" of liveness (disposable.md:292), metafunctions.md:151: (a), no change.

## 3. `@intrinsic`

**What it is.** A body-less declaration in std's per-architecture module that names an LLVM intrinsic and the
target features it needs (types/simd.md:183-193):

```efen
@intrinsic("llvm.x86.aesni.aesenc", target: "x86-64-v2+aes")
fn aesEncode(state: Simd<UInt8, 16>, key: Simd<UInt8, 16>) -> Simd<UInt8, 16>
```

The compiler reads the intrinsic's signature from LLVM and accepts the declaration when the bit sizes match; the
generator lowers a call to `llvm.call_intrinsic`. A call outside a copy whose target has the features is an error.

**Where it came from.** amber `dev/plans/S93.md` §8.3 and Q6 (vectors in std). Q6 offered (A) `@intrinsic`,
body-less, std only, on the trust list, or (B) `@asm` only, which stops register allocation across the call;
recommended A. S93 records it as "decided by the thread since v3", not by Edmond. efen commits 1beff6f
(2026-11-02, the section, "`@intrinsic` пишет только std"), e342a2c (same day, review fixes: the "std only"
sentence was dropped from the bullet and moved to the article's scope line, simd.md:19, which allows std and the
runtime), then a57bf93 and d8fe55e (models.md lists it among body-less externals). conditions.md:434 says any
package may write it, which contradicts simd.md:19.

**Recommendation: keep it, as a compiler-known function proved by its contract, std only.** An LLVM intrinsic is
an operation whose meaning the compiler's own back end defines; it is closer to an `@asm` instruction FLOW
knows than to foreign C code. So:

- A call is read by FLOW through the intrinsic's semantics where FLOW has them (a table to be defined by the `@asm`
  design note, ruling 38), and through the declaration's `model`, `requires` and `ensures` otherwise, exactly as a
  body-less `@abi(c)` stands by its model. Both give the status "stands by its model", not faith. The model is
  written by std and is not checked against LLVM's definition of the intrinsic: the same standing as a C
  function's model, which the checking build compares only where it can.
- Only std writes it (simd.md:19's "std and runtime" narrows to std, or keeps the runtime: Q2); conditions.md:434
  changes accordingly.
- Removing it means vectors in std go through `@asm` (S93 option B) and lose register allocation across each
  call; the S93 reason for A still holds.

## 4. Certification and proving

**What certification is in the docs.** certification.md and compile-time/plugins.md: a signed statement (in-toto,
ed25519) about a **plugin** — its hash, settings, entry points, the property claimed ("preserves the meaning of
sealed HIR on x86_64"), the level (L0 own signature to L3 machine proof against the semantics), issued by one of
several centres named in `build-config.md` section `trust`. It applies to three kinds of plugin the core does not
recheck: a post-sealing pass (G), an own code-generation target, a language plugin with hidden parameters; and,
by extension, to the pinned solver whose answer has no checkable proof. signing.md is a different mechanism: the
library author's key, supply chain only.

**Where it mixes with proving.** The registry gives a property the status «на вере, ручаются…» when a certified
tool touched the function, and `amber trust` prints "412 доказано, 3 на вере". That makes a tool's certificate a
proof status of a line of code, which ruling 38 rejects.

**Separation proposed.**

1. A property of the program has a proof status only: proved (FLOW, checked proof, solver with version), stands
   by a model (body-less foreign function), unproved (run-time check), violated, taken on faith (`assume`).
2. A build has a tool chain: the compiler, the code generator, certified plugins, the solver. Certification
   vouches for the tool chain. `amber trust` prints the tool chain as its own block, with certificates and rules;
   no property changes status because of it.
3. A plugin that produces code before sealing is not in the tool chain: its code is proved like written code.
   A plugin that changes code after sealing, or generates for a target, is a tool and needs a certificate under the
   project's rules. The cost is stated: after such a tool, the machine code is not the code FLOW proved; the
   proof holds for the sealed HIR, and the certificate is the only claim that the tool preserves it.
4. Hidden parameters of a language plugin are the one place where a plugin today makes program code FLOW does not
   see (plugins.md:62). Under "every line is proved" they must be visible to FLOW (Q8).

## 5. Order of the rewrite

1. Design note on `@asm` (parsing, which instructions FLOW models, what is "unproved for now") and on a body-less
   `@abi(c)` standing by its `model` (ruling 38's precondition). Not this line's work unless the coordinator says so.
2. After it: conditions.md, models.md, simd.md, glossary.md, foreign.md, diagnostic-groups.md, shared.md, the
   plugin and certification texts (2.3), philosophy.md, README.md, build-config.md, compilation-modes.md.
3. The items held by Q3-Q8 after the answers.
4. `dev/memory-rules` rows last, from the rewritten sources.
5. `docs/efen/memory/**`: line M; this plan hands it the content of 2.1-2.2 for system.md and layout/README.md.

## 6. Questions for Edmond

Decided from the rulings, not asked: `@asm` leaves every trust list (38); body-less `@abi(c)` stands by its model
(38); address and slot casts are proved (37); certified plugins change no proof status (38: certification is
another matter). Derived by this plan, not named by a ruling, and open to a veto: `@platform` is not a trust point
(its implementations have bodies; the constants come from the header reconciliation, foreign.md:652); a plugin may
not generate `assume`, so that each line taken on faith is in the user's text.

- Q1. Is a package with a body-less `@abi(c)` still marked a risk (notice `Trust`), or only a package with `assume`? Recommended: only `assume`; model-standing functions get their own kind in `efen proofs`, without a notice.
- Q2. `@intrinsic`: keep as a compiler-known function, std only, standing by the intrinsic's semantics or its model? Recommended: yes (section 3); the runtime gets vectors through std.
- Q3. `@abi(c)` with a body: the assumption that C calls it on one thread stands by the declaration (`shared` or not) and the checking build stops on a concurrent entry? Recommended: yes.
- Q4. `Self(raw:)`: accepted only when the raw value's origin is a foreign function whose model gives ownership; a literal (`File.adopt(raw: 3)`) does not compile? Recommended: yes.
- Q5. `thread var x: own T` with a value that is not `ImplicitlyDestroyable`: an error, the value goes into the thread context whose exit code releases it? Recommended: yes.
- Q6. `Mutex.Held` and other states that open shared memory: their lock code is proved, and is "unproved for now" until FLOW models atomics? Recommended: yes; only runtime and std declare such states, as today.
- Q7. `conforms Freezable` on a class over an external value: checked against its foreign methods' declarations (a `read self` method declares it writes nothing behind the value)? Recommended: yes.
- Q8. Hidden parameters of a language plugin and plugins with their own HIR node kind: must lower to code FLOW sees before sealing, or are forbidden? Recommended: lower before sealing; a node kind without lowering is an error.
- Q9. The configuration section `trust` keeps its name, its text saying it lists certification centres for tools? Recommended: yes.
- Q10. A function of a binary package (no source in the build): stands by its declaration and `model`, like a body-less `@abi(c)`, or the package's proofs travel with it in `efen.proofs` and are rechecked? Recommended: the proofs travel and the build rechecks them; a binary package without them stands by its models and is reported as such.
- Q11. A Z3 answer without a checkable proof: "proved by Z3 (pinned version)" with the solver counted as a tool of the build, or unproved until a checkable proof exists? Recommended: proved, with the solver in the tool chain that certification covers.
