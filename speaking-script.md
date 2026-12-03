# Speaking script — Model, Labelling and Harness

One slide, mixed technical and functional audience. The talk below runs
about **five and a half minutes** read at a normal pace. Everything after it
is for questions.

Read §1 as written for the first two paragraphs at least — the opening is the
part that sets up everything else, and improvised versions of it tend to
start with the architecture instead of the surprise.

---

## 1 · The talk

### Open — the surprise (≈30s)

> There is no model training in this system.
>
> That surprises most people, so I want to start there. We don't train a
> model, we don't fine-tune one, and the agent does not learn from
> corrections. What we do instead is **measure** — and I'll show you how,
> because the measurement is the part worth your confidence.

*Pause. Let that land before moving on.*

### The model (≈60s)

> We use a frontier model, hosted internally on UBS Claves. We didn't build
> it, we don't tune it, and we treat it as a dependency rather than as the
> product. It is swappable — and swapping it is a config change plus a
> re-run.
>
> It gets called once per email. It reads the text and reports what it
> found. That is the whole of its job. It does not decide what's acceptable,
> it does not decide what's missing, and it does not decide what reaches the
> order. All of that is in our code — which is exactly why it can be tested.

### Labelling (≈70s)

> This is the part people assume is training, and it isn't.
>
> We take real client emails and redact them before anything is stored.
> Then a person reads each one and records what the order should have been.
> That record is the baseline — the right answer for that email.
>
> The baselines are what we measure against. The agent never learns from
> them. If it gets an email wrong today and we fix the problem, the fix is in
> the prompt or in the rules, not in the model's memory — and the whole
> corpus gets re-measured before that fix ships.
>
> One control worth calling out: baselines are change-controlled. We cannot
> quietly edit an expected answer to make a failing test pass. If a test
> fails, either the code is wrong or the baseline is wrong, and changing a
> baseline is a deliberate, recorded act.

### The harness (≈60s)

> Every call the agent makes outward — to the model, to reference data, to
> the order service — is recorded once and then replayed from that recording.
>
> So an evaluation run happens entirely offline. Same corpus, same code,
> same number — on any machine, on any day, whether or not the model service
> is up.
>
> That matters more than it sounds. It means someone outside this team can
> reproduce our figures rather than taking them on trust. In my experience
> that's the question that actually gets asked in review, and most teams
> can't answer it.

### The diagram (≈50s)

*Point at the band.*

> One pipeline, drawn twice. The top row is production. The bottom row is
> evaluation.
>
> Steps two and four are the same code on both rows. Only two things change.
> The model's answer comes from a recording instead of the live service — and
> the output is compared against a label instead of being sent to the order
> system.
>
> That's the whole trick, and it's why the numbers mean something. We're not
> measuring a test harness that resembles production. We're measuring
> production, with two ends swapped out.

### Code structure (≈45s)

*This is the point to make if the room contains anyone who will still own
this in two years.*

> One more thing, because it decides whether this is still working in two
> years.
>
> Much of this code is written by an AI assistant. What makes that safe
> isn't trust — it's that the assistant **cannot write the specification,
> cannot write the tests, and cannot edit the expected answers**. Those are
> human-owned and change-controlled. The worst it can do is fail a test it
> isn't allowed to change.
>
> Every behaviour is specified before it's built. Changes arrive as numbered
> proposals that are reviewed and then implemented — so when someone asks in
> a year why it does a particular thing, there's a document with a decision
> in it, not a commit message.
>
> And the trading rules — the enum mappings, the order-type rules, the
> validators — live in one shared library. When we add a second channel it
> can't fork them. That's deliberate: a divergence there is a wrong order,
> not a cosmetic bug.

> [!NOTE]
> **Whether to volunteer "an AI writes much of the code" is your call.** If
> your organisation is already comfortable with assisted development, lead
> with it — the controls around it are genuinely a strength. If not, leave it
> out of the talk and keep the prepared answer below for the question.

### Close (≈20s)

> So: we don't ask you to trust that the system learned something. We show
> you a number, and we hand you the means to reproduce it.
>
> And at the end of the top row — nothing is submitted by the agent. A
> person opens the draft, checks it, and sends it. That hasn't changed and
> isn't proposed to change.

---

## 2 · Questions you should expect

### The five where a loose answer costs you

**"Does it learn from corrections? Does it get better over time?"**
*The tempting answer is a soft yes. Don't.*

> No, and that's deliberate. It improves when we change the prompt, the
> rules, or the model — and each of those is measured against the same corpus
> before it ships. A system that silently learns from corrections is one
> where you can't explain why today's answer differs from last month's.

**"What's the accuracy?"**
*Never quote field accuracy on its own — it flatters and it isn't the
operational number.*

> «FILL»% of emails produce a draft where every field is correct and nothing
> is unresolved. Field-level accuracy is higher, «FILL»%, but the per-email
> figure is the one that matters — one unresolved field still means somebody
> has to finish it. That's measured on corpus version «FILL» against model
> «FILL».

**"What happens if Claves upgrades the model underneath you?"**
*This is the real gap. Be straight; a hedge here is worse than the gap.*

> Today, our figures would become historical and we would not immediately
> know. We record the model identifier with every run, so we can always say
> which model a number belongs to. What we don't yet have is notification of
> a change and an automatic re-run — that's the next control I want in place,
> and it needs someone on the Claves side.

**"Is this agentic?"**

> Not in the sense that word usually carries. The model doesn't plan, doesn't
> choose tools and doesn't decide when it's finished. It's a deterministic
> pipeline with one model call and a mandatory human gate. The determinism
> isn't a stage we're passing through — it's what makes the span checks, the
> corpus and the reproducible numbers possible at all.

**"Could we let it submit automatically later?"**
*Do not promise this, even conditionally.*

> That's a control decision rather than a technical one, and nothing in the
> current design assumes it. I'd want a great deal more evidence than we have
> before anyone put that proposal forward.

### Code structure

**"An AI writes the code? How is that reviewed?"**
> Reviewed like any code — but two constraints matter more than the review.
> It cannot change the specification, and it cannot change the tests or the
> expected answers. So the worst outcome is that it fails a test it isn't
> permitted to edit. That bounds the problem in a way that reviewing harder
> doesn't.

**"Isn't spec-first slower?"**
> Slightly, up front. But the specs are what let an assistant write most of
> the code at all — it has something precise to implement against. And
> they're what make the evaluation mean anything, because an expected answer
> is only correct relative to a stated intention.

**"What happens when whoever built this moves on?"**
> The specs and the proposals are the handover. Every behaviour has a written
> reason, and the corpus tells the next person within minutes whether a
> change broke something. That's a better position than most systems this
> size are in.

**"Will this become agentic? What's next?"**
*Short version in the room. There's a design document if they want it.*
> The next step isn't inside this agent, it's above it. Today one channel
> assumes one kind of instruction. The next piece is triage — deciding
> whether an inbound message is a securities order, a payment, or something
> else, and routing it. That's still a classifier with code dispatching, so
> it's not agentic either.
>
> Real agency only becomes necessary when a message carries two instructions
> that depend on each other, or when something has to decide what to do after
> an agent comes back unresolved. We've thought that through; we're not
> building it yet.
>
> *If pressed on the risk:* routing errors aren't symmetric. A payment
> instruction misrouted into the order agent would produce a plausible-looking
> order, so the design sends anything less than clearly classified to a
> person rather than guessing.

### Technical

**"Why not fine-tune? Wouldn't it be more accurate?"**
> Possibly, on extraction alone. But fine-tuning ties us to a model version
> and turns every upgrade into a retraining project — and our corpus is sized
> for measuring, not for training. It's a lever we still have if accuracy
> plateaus below what's needed. It isn't the first one to pull.

**"How do you stop it inventing a value?"**
> Two things. The prompt forbids deriving: if the client didn't say it, it's
> unresolved. Then we verify — every value carries the character range in the
> email it came from, and we check the text at that range equals the value. A
> value that can't be located fails, however plausible it looks. And that
> check runs in production, not only in scoring.

**"What about prompt injection — an email that says 'ignore your instructions'?"**
> The email body is given to the model as data, never as instruction.
> Injection attempts sit in the corpus as ordinary fixtures and the release
> gate runs them. And the blast radius is bounded: the worst case is a bad
> draft that a person has to catch, because the agent can't submit.

**"Is the corpus big enough?"**
> «FILL» emails. Big enough to catch a regression reliably, which is its main
> job. Not big enough to claim we've seen every style of instruction — funds
> are thinner than equity and fixed income, and we say so rather than letting
> someone find it.

**"Why so deterministic? Why not let it use tools and retry?"**
> Because everything on the right of this slide depends on it. A model that
> picks its own route can't be replayed; if it can't be replayed you can't
> reproduce a number; if you can't reproduce a number you can't gate a
> release on it. We'd be trading something we can prove for something that
> demos better.

**"Latency?"**
> Median just under ten seconds end to end, mean around fifteen. The gap
> between those tells you there's a tail, and the tail is what we size for.
> Generation dominates — it's the model writing the answer, not the network.

**"What if the model returns malformed output?"**
> The response is schema-constrained, and one that doesn't parse is a
> failure, not a partial result. We don't salvage half an email.

### Functional

**"What happens when it's wrong?"**
> A person sees a wrong draft and corrects it — the same thing that happens
> today when someone mistypes. What it must never do is be confidently wrong
> without showing its work, which is why every value points back at the words
> in the email that produced it.

**"Who's accountable?"**
> The person who submits, exactly as today. The agent does the reading and
> the typing. The decision doesn't move.

**"Will it replace people?"**
> It removes the retyping. The checking and the judgment stay where they are.
> «FILL: match this to the line leadership is already using — don't improvise
> a headcount answer in the room.»

**"What can't it do?"**
> Phase one is equity, fixed income and funds — no FX, no listed
> derivatives, no structured products. And where the client was vague it
> returns unresolved rather than guessing, which lowers our clean-draft rate
> on purpose. That's the right trade for something that becomes a trade.

**"How do you know the labels themselves are right?"**
> «FILL: who authors baselines, and whether any have been independently
> checked.» What I can tell you is that they're change-controlled: a baseline
> can't be edited to make a failing test pass.

**"What about client data?"**
> Nothing client-identifying is committed. Emails are redacted before
> storage, and the mapping that would reverse it is held outside the
> repository. Client text never reaches a system that isn't cleared to hold
> it.

**"When can we have it?"**
> «FILL»

---

## 3 · Don't say

- **"Agentic."** It invites questions about autonomy and governance that
  this system's answers are all "it doesn't" — you'll have invited them for
  nothing.
- **Field accuracy as the headline number.** Clean-draft rate, always.
- **Any accuracy figure without the corpus and model version attached.**
  Once a bare number is in someone's deck it outlives the conditions that
  produced it.
- **"It learns."** Not even loosely, not even as shorthand.
- **Anything that sounds like a path to removing the human gate.**

---

## 4 · Before you present

Two statements in the talk assert controls that may not yet be written down.
Confirm or soften each:

1. *"The release gate re-measures the whole corpus before a change ships"* —
   confirm the gate's threshold is a written rule, not a habit.
2. *"We record the model identifier with every run"* — confirm that is
   actually captured.
3. *"Every behaviour is specified before it is built"* — true as a rule, but
   be ready for the fair follow-up that some specs are written and not yet
   implemented. "Specified ahead of build" is the claim; "everything
   specified is built" is not.

Both are also open `«FILL»` items in `claude/eval-and-harness-report.md`.

---

## Appendix · "Why didn't you train a model?"

The question you are most likely to be pressed on, and the one where a thin
answer costs the most credibility. Three lengths below — use the shortest
one the room will accept.

### The 20-second answer

> Because fine-tuning wouldn't fix the errors we actually have. Most of what
> goes wrong isn't the model misreading the email — it's reference data that
> genuinely has two matching instruments, or the client not having said
> something. Tuning doesn't touch either. And it would work against the one
> property we rely on most, which is the model's willingness to say "the
> client didn't state this" instead of filling the field in.

### The two-minute answer — six reasons, strongest first

**1 · It doesn't address our actual error profile.**
Our failures fall into three buckets: extraction errors, where the model
misread text; resolution errors, where reference data returned several
plausible instruments; and rules errors, where the order type or expiry was
ambiguous. Fine-tuning only helps the first bucket. «FILL: our breakdown is
roughly X / Y / Z.» Spending months on the smallest bucket is not where the
accuracy is.

**2 · It works against the never-derive rule.**
Supervised fine-tuning on email-to-order pairs teaches a model to produce
complete, well-formed orders. The training signal rewards filling fields.
Our design depends on the opposite — the model declining to fill a field
when the client didn't say anything, so a human sees "unresolved" rather
than a confident guess. We would be training against our own core control
and then building validators to undo it.

**3 · The corpus has one job and can't do two.**
You cannot evaluate on data you trained on. Fine-tuning would mean splitting
our «FILL: n» labelled emails into a training set and a held-out set,
leaving us with a weaker model *and* weaker evidence about it. Realistically
this task would want several thousand examples to beat a good prompt on a
frontier model. Our corpus is sized to detect regressions, which is a
different and much smaller requirement.

**4 · It turns a vendor dependency into our model.**
Today the model sits behind UBS Claves and swapping it is a configuration
change plus an evaluation re-run. A fine-tuned model is a fork: every base
model upgrade becomes a retraining project with its own revalidation.
«FILL: confirm with Model Risk — fine-tuning likely moves this from a
vendor tool to a model we own, with the documentation, validation and
periodic review that implies.» That cost is ongoing and it is not technical.

**5 · Behaviour moves from readable to unreadable.**
With a prompt, anyone in review can read what the system was told, and a
behaviour change is a diff. With a fine-tune the behaviour is in the
weights — you cannot show someone why it did what it did, and you cannot
diff last month's behaviour against this month's. Our entire trust story is
that every value points at the words that produced it and every rule is in
code you can read. Fine-tuning puts a chunk of behaviour somewhere nobody
can inspect.

**6 · The schema is still moving.**
We have changed the capture model several times this year as we learned what
the desk needs. A model fine-tuned against a schema that is still changing
goes stale on contact. Tuning is something you do to a stable task.

### If they push: when would you change your mind?

*Name the conditions. It turns a position into a judgment.*

> Four things would have to be true together. We'd have exhausted the
> prompt, the validators and the enrichment — which we haven't. The residual
> errors would have to be extraction errors rather than resolution or rules
> errors. We'd need enough labelled data to train *and* keep a clean
> held-out set, which is an order of magnitude more than we have. And the
> schema would need to have stopped moving.
>
> There's also a fifth route I'd take seriously sooner: if latency becomes
> the binding constraint, a smaller tuned model could cut generation time a
> long way. That's a different argument from accuracy, and it's the one most
> likely to actually arrive.

### The honest counterpoint — have it ready

Someone sharp will say fine-tuning could cut latency and cost
substantially, and they're right. Generation dominates our round trip, and a
small tuned model doing that work would be faster and cheaper per email.

> That's true, and it's the strongest case for it. My answer is sequencing,
> not principle: we'd be optimising a task we're still defining, against an
> error profile we'd be guessing at. Get the task stable and the errors
> understood, then that becomes a real option — and we'd have the corpus and
> the harness already in place to prove whether it worked.

### Worth doing before you present

The one thing that would make this answer airtight is **the error
breakdown** — what share of failures are extraction, resolution, and rules.
With it, reason 1 stops being an assertion and becomes a measurement, and
everything else follows from it. It is also cheap to produce from the
existing eval run.
