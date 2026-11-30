# Written exercise answers

Answers to the exercises in the notes that have no automated test.

The code and diagram answers live in the files themselves:

- **Ch. 3, Question 2 (Java → UML):** `plantuml/exercises/vehicles-uml-starter.puml`
- **Ch. 4, §4.3.1 (Cancel clears the fields):** `code/src/main/java/gui/ButtonClickExample.java`
- **Ch. 4, Exercise 10 layout:** `exercises/ex10-swing/src/main/java/RegistrationForm.java`
- **Ch. 8, Question 1 (UML diagram):** `plantuml/exercises/library-uml-starter.puml`

---

## Chapter 8 — Program Specification

### Question 1: Noun–verb analysis

**1. Nouns → candidate classes**

| Noun | Decision | Reason |
|------|----------|--------|
| library | **`Catalogue`** (rename) | Treat the library as the system itself. The part that holds state is the catalogue of items. |
| member | **`Member`** | An actor with its own state: member number, loans, late fee. |
| item | **`Item`** (abstract) | Common supertype for everything in the catalogue. |
| title | rejected → attribute of `Item` | A plain string value. |
| catalogue number | rejected → attribute of `Item` | A plain identifier. |
| book | **`Book`** | Named in the spec. A borrowable item. |
| DVD | **`DVD`** | Named in the spec. A borrowable item. |
| three weeks / one week | rejected → attribute value (`loanPeriodDays`) | Durations, not things. |
| reference-only item | **`ReferenceItem`** | Has different behaviour: it cannot be borrowed. |
| member number | rejected → attribute of `Member` | A plain identifier. |
| hold | **`Hold`** | Must be remembered over time and links a member to an item. |
| loan | rejected (for now) → state on the item (`borrower`, `dueDate`) | Could be promoted to a `Loan` class if loan history matters. |
| librarian | **`Librarian`** | An actor with different responsibilities. |
| catalogue | **`Catalogue`** | Holds and looks up the items. |
| late fee | rejected → attribute of `Member` | A number. |

**2. Verbs → responsibilities**

| Verb phrase | Assigned to |
|-------------|-------------|
| borrow an item | `Borrowable` / `LendableItem.borrow(member)` |
| return an item (implied) | `LendableItem.returnItem()` |
| log in with a member number | `Member.logIn(...)` (via `Person`) |
| place a hold on an item on loan | `Member.placeHold(item)`, which delegates to `LendableItem.placeHold(member)` |
| know whether an item is on loan | `LendableItem.isOnLoan()` |
| add new items to the catalogue | `Librarian.addItem(...)` → `Catalogue.addItem(item)` |
| waive a member's late fee | `Librarian.waiveLateFee(member)` → `Member.setLateFee(0)` |

**3. Inheritance vs. interface**

- **Book vs. DVD:** The only difference is the loan period, which is a *value*,
  not a behaviour. A single `LendableItem` class with a `loanPeriodDays` field
  would be enough. The diagram keeps `Book` and `DVD` as small subclasses only
  because the spec names them and they are likely to gain their own attributes
  later (author/ISBN, runtime/region). The trade-off is that a subclass per
  media type costs a new class for every new medium, while a field costs
  nothing.
- **Reference-only vs. borrowable:** Not every item supports `borrow`, so
  `borrow` should not be on `Item`. If it were, `ReferenceItem` would have to
  throw from an inherited method, which breaks the LSP. Instead, a
  `Borrowable` interface is realized only by lendable items (through
  `LendableItem`). Code that lends things depends on `Borrowable`.
- **Member vs. Librarian:** Both are people the library knows about, and both
  log in and have a name, so they share an abstract `Person`. The spec does
  *not* say that librarians log in or that a librarian can also borrow, so this
  is an assumption to check with the client. If librarians can borrow, a role
  design (a `Person` holding one or more roles) would be better than
  inheritance.

**4. Diagram:** see `plantuml/exercises/library-uml-starter.puml`.

### Question 2: Scenario walk-through — "A member places a hold on an item that is currently on loan"

| Step | Responsible class | Collaborators | Change to the diagram? |
|------|-------------------|---------------|------------------------|
| 1. Member is logged in and identifies the item (by catalogue number) | `Member` | `Catalogue.find(catalogueNumber)` | Needed a `find` method on `Catalogue` → added |
| 2. Check that the item can be held (it is borrowable) | `Member` | `Borrowable` | `placeHold` takes a `Borrowable`, so a `ReferenceItem` is rejected by the type system |
| 3. Check that the item is currently on loan | `LendableItem` | — | Needed `isOnLoan()` and a `borrower` field → added |
| 4. Create the hold | `LendableItem.placeHold(member)` | `Hold` | Needed a `Hold` class that knows its `Member`, `Item`, and date → added |
| 5. Remember the hold (in order, behind earlier holds) | `LendableItem` | `Hold` | Needed a `holds : List<Hold>` on the item → added |
| 6. (Later) when the item is returned, notify the next holder | `LendableItem.returnItem()` | `Hold`, `Member` | Works because the item keeps the queue |

After adding `Catalogue.find`, `isOnLoan`, `borrower`, and the `holds` list, a
second pass through the scenario goes through without any further changes.

**Who should know whether an item is on loan?**

1. **The item itself** (`LendableItem.borrower != null`). *Pro:* the question
   "is this on loan?" is always answered by one object you already have, and
   the item can manage its own hold queue. *Con:* the item now knows about
   members, and loan history is lost when the item is returned.
2. **The `Member`** (each member keeps a list of their loans). *Pro:* "what
   do I have out?" is easy to answer. *Con:* to find out whether a given item
   is on loan you would have to search every member, which is slow and
   scatters the information.
3. **A separate `Loan` / `LoanRegistry` class.** *Pro:* one place for the
   rules (due dates, late fees, history), and neither `Item` nor `Member` has
   to know about the other. *Con:* one more class, and every check has to go
   through the registry.

The diagram uses option 1 for simplicity. Option 3 is better once you need
loan history or fee calculations.

### Question 3: Use case — Reserve a study room

**Name:** Reserve Study Room
**Primary actor:** Student

**Preconditions**
- The student is signed in.
- The student has selected a room, a date, and a time slot.

**Trigger:** The student asks to reserve the selected room for the selected time.

**Success outcome:** A reservation for the selected room, date, and time is
recorded for the student, no other reservation exists for that room at that
time, and the student sees a confirmation with the reservation details.

**Main success scenario**
1. The student submits a request to reserve the selected room for the selected date and time.
2. The system checks that the room has no reservation that overlaps the selected time.
3. The system records the reservation for the student.
4. The system shows a confirmation with the room, date, and time.

**Extensions**
- **2a. The room has become unavailable** (someone else reserved an
  overlapping time after the student selected it):
  1. The system does not record a reservation.
  2. The system tells the student that the room is no longer available for
     that time and invites them to choose a different room or time.
  3. The use case ends without success. *The system state is unchanged.*
- **1a. The selected time is in the past or outside the room's bookable hours:**
  1. The system rejects the request and tells the student why.
  2. The student may choose a new time; resume at step 1. *The system state is
     unchanged.*

**Review check**
- One goal: reserve one room for one time slot. ✔
- Preconditions are stated as facts (signed in, already selected), not as setup steps. ✔
- Each step is either an actor action or an observable system responsibility. ✔
- Failure paths are in extensions, tied to steps 1 and 2. ✔
- The success outcome can be tested: you can check that the reservation exists, that there is no overlap, and that the confirmation is shown. ✔
- No UI widgets, classes, or database details are mentioned. ✔

**Scope check:** "Manage all of my room bookings" is an epic: it covers view,
cancel, change, and so on, which are several goals. "Build the room-booking
form" is an implementation task with no user goal. The exercise story is one
implementable user goal, which is why it maps cleanly onto one use case.

---

## Chapter 9 — Design Principles

### §9.3 Examples of SOLID in Java

- **The child constructor must call the parent's constructor (`super(...)`)
  → LSP (and encapsulation).** Every subclass object is guaranteed to have the
  parent's state properly initialized, so it can safely stand in wherever a
  parent is expected.
- **Generics → OCP and LSP.** `List<T>` or `Box<T>` is written once and works
  for types that did not exist when it was written, so it is open to extension
  and closed to modification. Bounded types (`<T extends Comparable<T>>`) say
  exactly what a type must support, which is substitutability checked by the
  compiler.
- **The `private` keyword → SRP and OCP (information hiding).** Clients cannot
  depend on internal details, so a class can change how it does its one job
  without breaking callers.
- **Interfaces as reference types (`List<String> xs = new ArrayList<>()`)
  → DIP and LSP.** High-level code depends on the abstraction, and any
  implementation can be swapped in.
- **Small single-method interfaces (`Comparable`, `Runnable`, `Iterable`,
  `ActionListener`) → ISP.** Classes only implement the capability they
  actually have, rather than one big "do everything" interface.
- **`@Override` and `final` → LSP / OCP.** `@Override` makes the compiler
  check that you really are refining the parent's contract. `final` lets a
  designer close a class or method to extension when substitution would be
  unsafe.

### §9.4 Which principle is violated? (`Report`)

The answer is in the notes: the **SRP**. Split it into `Report` (content),
`ReportFileWriter`, and `ReportEmailer`, optionally behind a `ReportOutput`
interface (DIP).
