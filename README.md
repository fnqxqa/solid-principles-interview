# SOLID Principles Interview Questions: Standard Answers, the Rectangle Trap, a Machine Coding Time Plan, and the Senior-Level Follow-Ups (With a Prep-Tool Decision Rule)

Most SOLID interview questions come in three waves: a definition-plus-example opener, scenario follow-ups that test whether you've actually been burned by a violation, and (for LLD/machine coding roles) a design round where you have to apply the principles under a clock. This article covers all three: the standard answers interviewers expect, the follow-up traps, a time-allocation strategy for machine coding rounds, and the senior-level questions that separate memorized definitions from real design judgment.

A quick note on tools: you don't need a paid course to answer SOLID questions. The answers are here. Where money actually matters is the algorithm and LLD rounds surrounding them. If that's your situation, **AlgoMonster Pro is listed at $99/year (billed annually) or $189 for lifetime access**, with a free tier to try first. Third-party reviews quote wildly different numbers for the same product, so confirm the live figure on their own page before paying.

👉 [Check AlgoMonster's current plans and prices on the subscribe page](https://algo.monster/subscribe?fpr=li69)

## AlgoMonster plans at a glance

AlgoMonster is a pattern-based interview prep platform built by ex-Google engineers, focused on algorithm questions. Its paid tier also includes a Low-Level Design course covering object-oriented design for non-algorithm rounds, which is the part most relevant to a SOLID-driven interview.

| Plan | Price & billing | What's included | Best for | Link |
| --- | --- | --- | --- | --- |
| Free | $0 | Limited access, restricted AI assistant usage, community support | Trying the pattern-based approach before paying | [Try the free tier](https://algo.monster?fpr=li69) |
| Pro | $99/year, billed annually (roughly $8.25/month) | Core Patterns, curated problem set (~300 problems), Company Question Banks, AI Coding Interview practice, Low-Level Design course, Foundation, LLM Fundamentals, Agentic Workflows, free updates | Most readers prepping for coding + LLD rounds on a normal timeline | [Start Pro on the annual plan](https://algo.monster/subscribe?fpr=li69) |
| Pro Lifetime | $189 one-time (against a $378 list price) | Everything in Pro, permanently, including future updates to that content | Anyone who expects to prep across multiple job searches or share a long runway | [Compare annual vs lifetime](https://algo.monster/subscribe?fpr=li69) |

Two caveats worth knowing before you click. First, specialized courses developed with external partners (such as Quant SWE Interview Prep) are sold separately and not part of Pro. Second, independent reviews of this product quote three different price pairs within the same year, so treat every figure above as something to reconfirm at checkout. AlgoMonster runs frequent promotions, and the honest reading of that spread is that prices move often.

One thing it does not do: teach SOLID itself. The Low-Level Design course covers OOD and system design for design rounds, but the five principles below are answerable straight from this article. If SOLID is your only gap, spend the $0 free tier's time here instead and keep your money.

## The five principles in one table

| Principle | One-line definition | Classic interview example |
| --- | --- | --- |
| Single Responsibility (SRP) | A class should have only one reason to change | A `User` class holds user data; email notifications belong in a separate `Notification` class |
| Open/Closed (OCP) | Software entities should be open for extension but closed for modification | New implementations added via interfaces or abstract classes without touching existing code |
| Liskov Substitution (LSP) | Subtypes must be substitutable for their base types without altering program correctness | A `Bird` extending `Animal` should replace `Animal` objects without unexpected behavior |
| Interface Segregation (ISP) | Clients should not be forced to depend on interfaces they do not use | Split a bloated `Manager` interface into `IEmployeeManager` and `IProjectManager` |
| Dependency Inversion (DIP) | High-level and low-level modules both depend on abstractions | Inject an `ISaver` interface instead of directly instantiating a `FileSaver` |

Memorize the definitions in the interviewers' own vocabulary: "one reason to change," "open for extension, closed for modification," "substitutable," "not forced to depend on interfaces they do not use," "depend on abstractions." Vague paraphrases read as secondhand knowledge.

## The five follow-up questions you will almost certainly get

**1. "Give a real-world example of applying SRP."**
An `Invoice` class generates and calculates invoices. Add printing to that same class and you've violated SRP, because printing is a separate reason to change. The fix is an `InvoicePrinter` class. If you want to sound senior, name the actors: whoever owns invoice rules is probably not whoever owns printer formatting.

**2. "Why does OCP matter?"**
Because existing code that stays untouched can't introduce new bugs. When requirements change, you extend through new implementations rather than refactoring working code across the codebase.

**3. "Describe a scenario where LSP is violated."**
This is the Rectangle trap, and it's the most-cited example for a reason. `Rectangle` has `setWidth`. `Square` inherits from it and overrides `setWidth` to change both width and height. Now every `Rectangle` consumer who expects only the width to change gets corrupted behavior. In statically typed languages like Java, LSP violations surface as `ClassCastException` or similar; in dynamic languages they surface as runtime surprises, which are worse because nothing warns you. The deeper rule: a subclass must not strengthen preconditions, weaken postconditions, or break base-class invariants.

**4. "What does ISP buy you?"**
Small interfaces limit the blast radius of change. When an interface is huge, every change ripples into all implementing classes. Segmented interfaces mean each module depends only on the methods it actually uses.

**5. "Show DIP in action."**
A `ReportGenerator` that directly instantiates `FileSaver` is tightly coupled. Inject an `ISaver` interface instead, and at runtime you can swap in `FileSaver`, `DatabaseSaver`, or whatever comes next. The same logic is why DIP helps automated testing: a service depending on a repository interface can have that repository replaced with a mock, so tests exercise only the unit under test.

## The SRP deep dive: where machine coding rounds are actually won

Front-page articles stop at the five definitions. Machine coding interviewers go further, and this is where you can outscore candidates who memorized the textbook.

**Two tests for spotting an SRP violation.** The first is the *axis of change* test: list every reason the class might change. If those reasons come from different teams, stakeholders, or business processes, it violates SRP. The second is the one-sentence test: if you need the word "and" to describe the class ("manages inventory AND calculates fees"), split it.

**The Library Management System answer.** For the classic "Design a Library Management System following SOLID principles" prompt, start with actors. Librarians manage inventory, members borrow and return books, accountants calculate late fees. Three actors map to `InventoryManager`, `BorrowingService`, and `FeeCalculator`. Then say explicitly that `Book` is a data entity representing a single domain concept and doesn't need splitting. Knowing what *not* to split signals judgment.

**A 60-90 minute machine coding round, in three phases:**

1. **First 20 minutes:** Write coarse-grained classes (`ParkingLot`, `Vehicle`, `Ticket`) and get basic functionality working. Proving you can deliver matters more than early elegance.
2. **Next 20 minutes:** Extract the most volatile responsibility, which is almost always fee calculation, because interviewers love asking "what if pricing changes?" Pull out a `FeeCalculator`.
3. **Final 20 minutes:** If time remains, extract one more responsibility like `SpotManager`. For everything else, leave explicit TODOs: "In production, I would extract PaymentProcessor and TicketValidator." Naming your own shortcuts reads as maturity, not weakness.

When the interviewer then says "add VIP parking," narrate the refactor plan before touching code: the change affects spot allocation, so `SpotManager` updates, while fee calculation and payment stay untouched because of SRP. That sentence demonstrates isolation of change, which is the entire point of the exercise.

**Code smells that give you away.** Interviewers scan for these:

| Violated principle | Smell interviewers hunt for |
| --- | --- |
| SRP | God Class / Large Class |
| OCP | Shotgun Surgery (one change forces edits across many classes) |
| LSP | Refused Bequest (a subclass that ignores inherited methods) |
| ISP | Fat Interface |
| DIP | Concrete Dependency |

Concretely: method names containing "and" (`saveAndCalculate()`), a `ParkingSpot` class importing an email library, a unit test for `parkVehicle()` that needs mocks for the database, email service, payment gateway, and logger, and any 200-plus-line class with unrelated methods. The long class is a symptom; the other three are diagnoses.

**Three follow-ups with strong answers.** On "isn't this over-engineering?": concede the solo-project case, then note that in a team setting the pricing team can deploy fee changes independently, and `FeeCalculator` can be unit tested without mocking databases or payment gateways. On shared data: two classes reading the same occupancy data via a read-only `OccupancyTracker` does not violate SRP, as long as neither crosses into the other's behavior. On cross-cutting concerns like logging: "Logging is not a business responsibility of FeeCalculator. In a real system I'd use a logging framework that intercepts calls via decorators or proxies; from scratch, the Decorator pattern wraps logging around the class without modifying it."

For the AlgoMonster question, its Low-Level Design course is built for exactly this kind of non-algorithm round, alongside the algorithm pattern material that forms its core.

👉 [See what's inside AlgoMonster Pro, including the Low-Level Design course](https://algo.monster/subscribe?fpr=li69)

## Senior-level questions to expect

At staff or senior levels, definitions stop being the question. Expect variations of these:

- **"How do you handle SOLID principles conflicting with performance requirements?"** Acknowledge the trade-off: hot paths sometimes justify direct coupling to avoid indirection costs. The strong answer names the boundary and documents it, rather than claiming principles are absolute.
- **"How do you refactor a legacy system that ignores SOLID, and how do you prioritize?"** Start where change is frequent. Violations in code nobody touches can wait; violations in code every feature request hits cannot. Pair prioritization with the technical-debt question: each unisolated change reason compounds the cost of every future change.
- **"Design a plugin system using OCP"** or **"an authentication module that is extensible but must not be modified."** Both want the same answer: a stable interface contract plus a registration/discovery mechanism, so new plugins and new auth providers arrive as additions.
- **"How do you maintain OCP when versioning an API?"** New versions extend the surface rather than mutating existing endpoints' contracts.
- **"How do you apply ISP to third-party libraries?"** Wrap the library in your own narrow interface so your code depends on what it needs, and swapping or stubbing the vendor later stays cheap. The same wrapping pattern answers the DIP-and-third-party-API question.
- **"How does DIP relate to TDD and CI/CD?"** Interfaces make units testable in isolation, which is a precondition for fast, reliable pipelines.
- **"How does applying SOLID in a monolith differ from microservices?"** The principles hold at both levels, but granularity changes; see the next section.
- **"What happens when LSP is violated across multiple modules in a large system?"** Conditional logic based on concrete types spreads, testing complexity grows, and eventually callers build defensive checks that fossilize the hierarchy. Refactoring means finding the real contract the subclasses share and lifting it into the base abstraction.

## FAQ

**When is LSP violated, in one sentence?**
When a subclass cannot stand in for its base class without changing program behavior: the `Square`-inherits-`Rectangle` case where `setWidth` also mutates height, or any subclass that throws where the base class contract promised success.

**Isn't splitting every class into tiny ones over-engineering?**
Sometimes, yes, and saying so helps you. The axis-of-change test keeps you honest: separate classes for separate actors, single classes for single-domain data entities. In a team, isolation buys independent deploys and independent tests. In a solo prototype, it can just buy you file-count inflation.

**How does SRP relate to microservices?**
At the class level, SRP means one responsibility per class. At the service level, it means one business capability per service. But not every SRP class deserves to become a microservice; doing that produces a distributed monolith. The move from LLD to system design is grouping classes that share data and change together, like `FeeCalculator`, `DiscountEngine`, and `PricingPolicy`, into one Pricing Service.

## Who should pay for what

If you're preparing only for a design-heavy interview where SOLID dominates, everything above is your prep; use a free practice environment and skip the purchase. If you're also facing algorithm rounds, pattern-based prep pays for itself quickly: AlgoMonster teaches roughly 48 reusable templates against a curated set of about 300 problems, with a flowchart for mapping any new problem to its pattern, and the LLD course covers the OOD side of design rounds. Free problem banks like LeetCode's free tier remain fine for volume practice once you know the patterns; the paid product buys structure and speed.

👉 [Start with AlgoMonster's free tier and upgrade when the pattern approach clicks](https://algo.monster?fpr=li69)

One last checkout check: prices on this product move frequently enough that three reviewers found three different numbers in one year, so confirm the live figure on the subscribe page before paying, and note that partner-developed courses like Quant SWE prep are billed separately from Pro.
