# ISO2-2025-Grupo3A04G1-Testing-P1

**Owners:** David Villanueva Fiz and Pablo Cabrera Haro

## Test Case Design — Problem 1: Parking fee calculator (TW.02.01)

| Step | Responsible | Deliverable |
|---|---|---|
| Step 1 – Implement the program | Pair 1 | Maven project `ISO2-2025-Grupo3A04G1-Testing-P1` |
| **Step 2 – Design the test cases (this document)** | **Pair 2**: David Villanueva Fiz, Pablo Cabrera Haro | `ISO2-2025-Grupo3A04G1-Testing-P1.pdf` (branch `test_design`) |
| Step 3 – Implement the test cases in JUnit | Pair 3 | Test classes in the `hotfix` branch |

**Code version analysed:** branch `test_design`, commit `2ff161f` ("Initial commit: parking fee calculator"),
package `es.uclm.iso2.parking` (`ParkingStay`, `ParkingFeeCalculator`, `ParkingApp`).

**Theoretical framework.** Everything in this document follows *Software Engineering II – Lesson 04, Testing Management*
(Tema 04). Each section cites the slide whose definition or procedure is applied. Abbreviations for the
test-value techniques (slides 29–31):

| Abbreviation | Technique (Tema 04) |
|---|---|
| **EC** | Equivalence partitioning: a representative value of an equivalence class (slide 29) |
| **BV-L** | Boundary values, *lightweight* variant: the boundary of the class and the boundary of the adjacent class (slide 30) |
| **BV-H** | Boundary values, *heavy* variant: additionally, the values right before/after the boundaries (slide 30) |
| **EG** | Error guessing: values where a failure is suspected based on experience (slide 31) |

As slide 32 requires, the techniques are also applied to the **output** set: every expected result is either a fee
(`BigDecimal`, scale 2) or an exception, and exceptions are treated as one more output value. Every expected
result in this document (the *oracle*, slide 8) was obtained by computing the business rules by hand and was then
cross-checked by executing the current implementation.

## Test oracle and acceptance criteria

This section states, for Pair 3, **how the expected result of every test case was decided** (the oracle, slide 8)
and **when a test case and a test suite are accepted**.

### Business rules used as the oracle

Where the problem statement is ambiguous, the assumptions documented by Pair 1 in the Javadoc of
`ParkingFeeCalculator` were adopted:

| Rule | Criterion adopted | Example |
|---|---|---|
| Free time | The first 30 minutes are free **once per stay** (not once per day); if the stay crosses midnight, the free minutes are used up across the days | 15/01 23:50 → 16/01 00:20 = 0.00 € (10 + 20 free minutes) |
| Rate | €0.05 per minute from minute 31 | 31 min = 0.05 €; 429 min = 19.95 € |
| Daily limit | The €20 limit is applied to each **calendar day** (the stay is split at every midnight), not to each 24-hour period | 15/01 12:00 → 16/01 12:00 = 40.00 € |
| Unit of time | Only **complete minutes** are counted: the seconds are truncated (`Duration.toMinutes()`) | 30 min 59 s = 0.00 € |
| Result format | `BigDecimal` with scale 2, rounding `HALF_UP` | `20.00`, not `20` |
| Exit = entry | It is a valid stay with a fee of 0 | 0.00 € |
| Validations | Done in the `ParkingStay` constructor, as the statement asks: null entry/exit → `NullPointerException`; exit earlier than entry → `IllegalArgumentException` | — |

Every expected result was computed by hand from these rules and then **cross-checked by running the current
implementation**. Both agree in all the test cases of this document.

### Pass criteria for a test case

| Type of expected result | The test case passes when… |
|---|---|
| Fee | the returned `BigDecimal` is **exactly** the expected amount with 2 decimals (comparison of value and scale, e.g. `assertEquals(new BigDecimal("20.00"), fee)`) |
| Exception | the **exact class** is thrown (`NullPointerException`, `IllegalArgumentException`, …) **and** its message is exactly the expected one (e.g. "Exit time cannot be earlier than entry time") |
| `ParkingStay` object | it is created without exception **and** `getEntryTime()` / `getExitTime()` return exactly the values given |
| Console (`ParkingApp`) | the text written to `System.out` contains exactly the expected message (fee message or error message) |

### Acceptance criteria for the test suites

| Criterion | It is met when… | Section |
|---|---|---|
| Each use | every test value of section 4 is used in at least one test case | 6 |
| Pairwise | every pair of values of any two parameters is visited at least once (pairs of two invalid values excluded) | 7 |
| Decision coverage | every decision of the code evaluates to true and to false at least once | 8 |
| MC/DC | every condition is shown to determine the result of its decision independently | 9 |
| Common rule | an invalid value is only combined with valid values, so that the exception observed can only be caused by that value | 6, 7 |
| Step 3 coverage | Jacoco reports at least 80% coverage, including `ParkingFeeCalculator.calculate` (problem statement) | — |

### Criteria pending confirmation

Two criteria are **interpretations** of the statement, not explicit requirements, and should be confirmed with
Pair 1 / the customer:

* **Daily limit per calendar day** (EG-4). If the "maximum daily limit" meant each 24-hour period, the expected
  result of 15/01 12:00 → 16/01 12:00 would be 20.00 € and that test case would **fail** against the current code
  (a defect would be detected).
* **Truncation of incomplete minutes** (S2, EG-2, EG-3). If every started minute had to be charged, the expected
  results of the cases with seconds would change.

The behaviour at the limits of `LocalDateTime` (EG-6) and the end of the input in the console (U10, X7) are not
specified either; the expected results in this document describe what the code currently does and are
marked as probable defects.

---

## 2. Test units

In object-oriented programming the test unit is assumed to be the **class** (slide 14). The program has three
classes, and therefore three test units:

| Test unit | Methods to be tested | Testing level / type (slides 10–17) | Justification |
|---|---|---|---|
| **TU1 – `ParkingStay`** | `ParkingStay(LocalDateTime entryTime, LocalDateTime exitTime)`, `getEntryTime()`, `getExitTime()` | Unit test; black box (spec of the validations) + white box (its 3 decisions) | Holds the input validations required by the statement: null objects and exit earlier than entry must throw an exception. The getters are trivial, so they are tested as the post-condition of the constructor (the object keeps the given values). |
| **TU2 – `ParkingFeeCalculator`** | `calculate(ParkingStay stay)` | Unit test; black box (business rules) + white box (loop and decisions) | **Critical method** that implements the business logic (30 free minutes, €0.05/min, €20 daily limit). The 80% coverage required in Step 3 must include it. |
| **TU3 – `ParkingApp`** | `main(String[] args)` | Integration test (slide 15) of TU1 + TU2 with the console; black box (slide 11) | Command-line interface: reads two lines from `System.in` and writes to `System.out`. Contains no business rules (it only parses and shows messages), so it is tested by redirecting the standard input/output and comparing the printed message with the expected one. |

The domain classes (TU1, TU2) are not coupled to the user interface (TU3), so they can be tested in isolation,
which is why TU1 and TU2 get the in-depth unit tests and TU3 is covered at integration level.

---

## 3. Variables to be considered

Following the bank-account exercise of the theory (slides 35–36), the variables are not only the formal
parameters: every piece of data that changes the behaviour of the method is considered, even when it is not passed
directly (as the state of `this` in the exercise).

### TU1 – `ParkingStay` constructor

| Variable | Type | Why it matters |
|---|---|---|
| `entryTime` | `LocalDateTime` (may be `null`) | `Objects.requireNonNull` (line 14) throws `NullPointerException` if it is null. |
| `exitTime` | `LocalDateTime` (may be `null`) | `Objects.requireNonNull` (line 15) throws `NullPointerException` if it is null; `exitTime.isBefore(entryTime)` (line 17) throws `IllegalArgumentException`. |
| *Output* | `ParkingStay` object or exception | The getters must return exactly the values given. |

### TU2 – `ParkingFeeCalculator.calculate(ParkingStay stay)`

The only formal parameter is `stay`, but since `ParkingStay` is immutable and already validated, the behaviour of
`calculate` depends on the data it encapsulates. That data is described with three variables that we can control
when we build the stay:

| Variable | Description | Why it matters |
|---|---|---|
| `stay` | the `ParkingStay` object, or `null` | `Objects.requireNonNull(stay)` (line 24). |
| **Entry** (E) | entry date-time of the stay | Its position relative to **midnight** determines how the stay is split into calendar-day segments (lines 33–34), and so how the 30 free minutes are spread and how many times the €20 limit is applied. |
| **Length** (L) | minutes between entry and exit (exit = entry + L) | Determines free minutes (L ≤ 30), charged minutes, the daily limit (reached at 430 min: 0.05 · (430 − 30) = 20) and the number of days. Negative length and null exit are invalid. |
| **Exit seconds** (S) | second-of-minute of the exit | `Duration.toMinutes()` (line 36) truncates: an incomplete minute is not charged. |
| *Output* | fee (`BigDecimal`, scale 2) or exception | Slide 32. |

### TU3 – `ParkingApp.main`

| Variable | Description | Why it matters |
|---|---|---|
| **Entry line** (U) | first line read from `System.in` | Parsed with pattern `dd/MM/uuuu HH:mm` and `ResolverStyle.STRICT` (line 27). |
| **Exit line** (X) | second line read from `System.in` | Parsed the same way (line 30); only read if the entry line was valid. |
| *Availability of input* | whether `System.in` still has a line (end of file) | `Scanner.nextLine()` throws `NoSuchElementException` when there is no line. |
| *Output* | message written to `System.out` | Fee message or one of the two error messages (lines 35, 38, 40). |

---

## 4. Test values

Tables in the format of the theory exercise (slide 37): for each variable, its equivalence classes and the
test values obtained from them, indicating the technique used. Expected results were verified against the code.

### 4.1 TU1 – `ParkingStay`

Reference entry: `T2` = 15/01/2025 10:00. `LocalDateTime` has nanosecond precision, while the console works in
minutes, so the boundary `exit = entry` is analysed at both precisions.

| Variable | Equivalence classes | Test values | Technique | Expected result |
|---|---|---|---|---|
| `entryTime` | EC-T1: `null` (invalid) · EC-T2: any non-null date-time (valid) | T1 = `null` | EC | `NullPointerException` ("Entry time cannot be null") |
| | | T2 = 15/01/2025 10:00 | EC | object created |
| `exitTime` | EC-X1: `null` (invalid) · EC-X2: exit < entry (invalid) · EC-X3: exit ≥ entry (valid) | X1 = `null` | EC | `NullPointerException` ("Exit time cannot be null") |
| | | X2 = 15/01/2025 09:59 (entry − 1 min) | BV-L (adjacent class, minute precision) | `IllegalArgumentException` ("Exit time cannot be earlier than entry time") |
| | | X3 = 15/01/2025 09:59:59.999999999 (entry − 1 ns) | BV-L (adjacent class, nanosecond precision) | `IllegalArgumentException` ("Exit time cannot be earlier than entry time") |
| | | X4 = 15/01/2025 10:00 (exit = entry) | BV-L (boundary of the valid class) | object created; getters return T2 and X4 |
| | | X5 = 15/01/2025 10:00:00.000000001 (entry + 1 ns) | BV-H | object created |
| | | X6 = 15/01/2025 10:01 (entry + 1 min) | BV-H (minute precision) | object created |

### 4.2 TU2 – `ParkingFeeCalculator.calculate`

| Variable | Equivalence classes | Test values | Technique | Expected result |
|---|---|---|---|---|
| `stay` | null (invalid) · valid stay | `null` | EC | `NullPointerException` ("Parking stay cannot be null") |
| **Entry** | EC-E1: null (invalid, detected by TU1) | E1 = `null` | EC | `NullPointerException` ("Entry time cannot be null") |
| | EC-E2: entry far from midnight (the stay does not need to be split unless it is long) | E2 = 15/01/2025 10:00 | EC | see Length |
| | EC-E3: entry at the start of a calendar day | E3 = 15/01/2025 00:00 | BV-L (first instant of the day) | see Length |
| | EC-E4: entry close to midnight (the free minutes are split between two days) | E4 = 15/01/2025 23:50 | EG | see Length |
| | (special calendar day) | E5 = 28/02/2024 23:50 (stay goes through 29 February) | EG | see Length |
| **Length** (min) | EC-L1: exit null (invalid) | L1 = null exit | EC | `NullPointerException` ("Exit time cannot be null") |
| | EC-L2: L < 0 (invalid) | L2 = −1 | BV-L (adjacent to 0) | `IllegalArgumentException` |
| | EC-L3: 0 ≤ L ≤ 30 → free | L3 = 0 | BV-L | 0.00 € |
| | | L4 = 1 | BV-H | 0.00 € |
| | | L5 = 29 | BV-H | 0.00 € |
| | | L6 = 30 | BV-L | 0.00 € |
| | EC-L4: 30 < L < 430 → 0.05 · (L − 30) | L7 = 31 | BV-L | 0.05 € |
| | | L8 = 429 | BV-H (last value below the limit) | 19.95 € |
| | EC-L5: L ≥ 430 within one day → €20 limit | L9 = 430 | BV-L (0.05 · 400 = 20.00) | 20.00 € |
| | | L10 = 431 | BV-H (20.05 → limited to 20.00) | 20.00 € |
| | EC-L6: stay of several calendar days | L11 = 1440 (exactly 24 h) | BV-L / EG | depends on Entry: 40.00 € (E2), 20.00 € (E3, E4, E5) |
| | | L12 = 4320 (3 days) | EC | 80.00 € (E2), 60.00 € (E3, E4, E5) |
| **Exit seconds** | EC-S1: exit on a whole minute | S1 = :00 | EC | as above |
| | EC-S2: incomplete last minute | S2 = :59 | EG (truncation of seconds) | same fee as S1: the incomplete minute is not charged |

The exit of a test case is computed as Entry + Length minutes + Exit seconds; when Entry = E1 (`null`) the exit
is computed from 15/01/2025 10:00, so that only the entry is invalid.

The heavy variant is applied to the boundaries where the output equation changes (0, 30 | 31, 429 | 430).
The values 32 and 428 were discarded as they follow the same equation as 31 and 429 and would not detect any new
failure (MINIMAX criterion, slides 6 and 28).

**Additional error-guessing values (slide 31).** These do not fit the Entry × Length × Seconds model, so they are
specified as individual test cases and added to every test suite of sections 6 and 7:

| Id | Entry → Exit | Suspected failure | Expected result |
|---|---|---|---|
| EG-1 | 31/12/2024 23:45 → 01/01/2025 00:45 | Change of year when splitting by days | 1.50 € (15 + 15 free minutes, 30 charged) |
| EG-2 | 15/01/2025 23:59:30 → 16/01/2025 00:31:00 | Entry with seconds: a segment shorter than one minute before midnight | 0.05 € (the 30 s segment counts 0 minutes, 31 minutes on the second day) |
| EG-3 | 15/01/2025 10:00:30 → 15/01/2025 10:31:00 | Seconds in the entry: 30 min 30 s parked | 0.00 € (truncated to 30 minutes) |
| EG-4 | 15/01/2025 12:00 → 16/01/2025 12:00 | The "daily limit" is applied per calendar day, not per 24 h | 40.00 € (while 15/01 23:50 → 16/01 23:50, also 24 h, costs 20.00 €) |
| EG-5 | 01/01/2025 10:00 → 01/01/2026 10:00 | Very long stay (loop of 366 iterations, accumulated rounding) | 7320.00 € (366 calendar days × 20) |
| EG-6 | `LocalDateTime.MAX` − 1 h → `LocalDateTime.MAX` | Extreme dates: computing the next midnight overflows | `java.time.DateTimeException` (not documented and not caught) |

EG-4 and EG-6 reveal points that are **not defined in the specification** (whether the €20 limit is per calendar
day or per 24-hour period; behaviour at the limits of `LocalDateTime`): Pair 1 should confirm them.

### 4.3 TU3 – `ParkingApp.main`

Exit lines are chosen relative to the reference entry line U1 (15/01/2025 10:00).

| Variable | Equivalence classes | Test values | Technique | Expected output |
|---|---|---|---|---|
| **Entry line** | EC-U1: correct format and existing date (valid) | U1 = `15/01/2025 10:00` | EC | the exit line is requested |
| | | U3 = `29/02/2024 10:00` | BV-L (29 February in a leap year) | the exit line is requested |
| | EC-U2: incorrect format (invalid) | U2 = `15-01-2025 10:00` | EC | "Error: invalid date/time format. Use dd/MM/yyyy HH:mm." |
| | | U7 = `15/01/2025 9:00` | EG (hour with one digit) | same error message |
| | | U8 = `` (empty line) | EG | same error message |
| | | U9 = ` 15/01/2025 10:00` (leading space) | EG | same error message |
| | EC-U3: correct format but non-existent date/time (invalid, STRICT) | U4 = `29/02/2025 10:00` | BV-H (29 February, non-leap year) | same error message |
| | | U5 = `31/04/2025 10:00` | BV-H (day 31 of a 30-day month) | same error message |
| | | U6 = `15/01/2025 24:00` | BV-H (hour 24) | same error message |
| | EC-U4: no input available | U10 = end of file | EG | uncaught `NoSuchElementException` |
| **Exit line** | EC-X1: valid and later than or equal to the entry | X1 = `15/01/2025 11:00` | EC | "Total parking fee: 1.50 €" |
| | | X3 = `15/01/2025 10:00` (= entry) | BV-L | "Total parking fee: 0.00 €" |
| | EC-X2: valid but earlier than the entry | X2 = `15/01/2025 09:59` | BV-L | "Error: Exit time cannot be earlier than entry time" |
| | EC-X3: incorrect format or non-existent date | X4 = `15-01-2025 11:00` | EC | "Error: invalid date/time format. Use dd/MM/yyyy HH:mm." |
| | | X5 = `31/04/2025 10:00` | BV-H | same error message |
| | | X6 = `` (empty line) | EG | same error message |
| | EC-X4: no input available | X7 = end of file | EG | uncaught `NoSuchElementException` |

The value U10/X7 reveals a **probable defect**: when the standard input is closed, `main` ends with a stack trace
instead of an error message, because `NoSuchElementException` is not handled.

---

## 5. Maximum number of test cases (combinatorial)

The maximum number of test cases is the Cartesian product of the test values ("All combinations", slide 41):

| Test unit | Calculation | Test cases |
|---|---|---|
| TU1 – `ParkingStay` | \|entryTime\| × \|exitTime\| = 2 × 6 | **12** |
| TU2 – `calculate` | \|Entry\| × \|Length\| × \|Exit seconds\| = 5 × 12 × 2 = 120, plus `stay = null` (1) and the 6 EG cases | **127** |
| TU3 – `ParkingApp` | \|Entry line\| × \|Exit line\| = 10 × 7 | **70** |
| **Total** | 12 + 127 + 70 | **209** |

Many of these combinations are redundant: when an invalid value appears, the exception it raises hides the rest
of the values. For example, the 24 combinations with E1 all give the same `NullPointerException`, and in TU3 the
exit line is never read for the 8 invalid entry lines (56 combinations).

---

## 6. Test cases for each use coverage

*Each use* coverage requires every interesting value to be used in at least one test case (slides 38 and 42,
"Each choice"). The theoretical minimum is the size of the biggest set of values. Values are combined
iteratively as in slide 42. As an extra rule (slide 32, exceptions as outputs), **an invalid value is only combined
with valid values**, so that the exception that is observed can only be caused by that value.

### 6.1 TU1 – `ParkingStay` (6 test cases = |exitTime|)

| TC | entryTime | exitTime | Expected result |
|---|---|---|---|
| EU-S-1 | T1 = null | X4 = 15/01/2025 10:00 | `NullPointerException` ("Entry time cannot be null") |
| EU-S-2 | T2 = 15/01/2025 10:00 | X1 = null | `NullPointerException` ("Exit time cannot be null") |
| EU-S-3 | T2 | X2 = 15/01/2025 09:59 | `IllegalArgumentException` ("Exit time cannot be earlier than entry time") |
| EU-S-4 | T2 | X3 = 15/01/2025 09:59:59.999999999 | `IllegalArgumentException` ("Exit time cannot be earlier than entry time") |
| EU-S-5 | T2 | X5 = 15/01/2025 10:00:00.000000001 | object created; `getEntryTime()` = T2, `getExitTime()` = X5 |
| EU-S-6 | T2 | X6 = 15/01/2025 10:01 | object created; `getEntryTime()` = T2, `getExitTime()` = X6 |

### 6.2 TU2 – `calculate` (12 test cases = |Length|, plus `stay = null` and EG-1 to EG-6)

Construction (slide 42 format):

| Iteration | Test case added (Entry, Length, Seconds) | Values still not visited |
|---|---|---|
| 0 | none | Entry = {E1, E2, E3, E4, E5}; Length = {L1, L2, L3, L4, L5, L6, L7, L8, L9, L10, L11, L12}; Seconds = {S1, S2} |
| 1 | (E1, L3, S1) | Entry = {E2, E3, E4, E5}; Length = {L1, L2, L4, L5, L6, L7, L8, L9, L10, L11, L12}; Seconds = {S2} |
| 2 | (E2, L1, S2) | Entry = {E3, E4, E5}; Length = {L2, L4, L5, L6, L7, L8, L9, L10, L11, L12} |
| 3 | (E3, L2, S1) | Entry = {E4, E5}; Length = {L4, L5, L6, L7, L8, L9, L10, L11, L12} |
| 4 | (E4, L4, S2) | Entry = {E5}; Length = {L5, L6, L7, L8, L9, L10, L11, L12} |
| 5 | (E5, L5, S1) | Length = {L6, L7, L8, L9, L10, L11, L12} |
| 6 | (E2, L6, S1) | Length = {L7, L8, L9, L10, L11, L12} |
| 7 | (E3, L7, S2) | Length = {L8, L9, L10, L11, L12} |
| 8 | (E4, L8, S1) | Length = {L9, L10, L11, L12} |
| 9 | (E5, L9, S2) | Length = {L10, L11, L12} |
| 10 | (E2, L10, S1) | Length = {L11, L12} |
| 11 | (E3, L11, S2) | Length = {L12} |
| 12 | (E4, L12, S1) | **none: each use reached** |

Resulting test cases:

| TC | Entry | Length (min) | Exit seconds | Resulting exit | Expected result |
|---|---|---|---|---|---|
| EU-01 | E1 = null | L3 = 0 | S1 = :00 | 15/01/2025 10:00:00 | `NullPointerException` ("Entry time cannot be null") |
| EU-02 | E2 = 15/01/2025 10:00 | L1 = null exit | S2 = :59 | null | `NullPointerException` ("Exit time cannot be null") |
| EU-03 | E3 = 15/01/2025 00:00 | L2 = -1 | S1 = :00 | 14/01/2025 23:59:00 | `IllegalArgumentException` ("Exit time cannot be earlier than entry time") |
| EU-04 | E4 = 15/01/2025 23:50 | L4 = 1 | S2 = :59 | 15/01/2025 23:51:59 | 0.00 € |
| EU-05 | E5 = 28/02/2024 23:50 | L5 = 29 | S1 = :00 | 29/02/2024 00:19:00 | 0.00 € |
| EU-06 | E2 = 15/01/2025 10:00 | L6 = 30 | S1 = :00 | 15/01/2025 10:30:00 | 0.00 € |
| EU-07 | E3 = 15/01/2025 00:00 | L7 = 31 | S2 = :59 | 15/01/2025 00:31:59 | 0.05 € |
| EU-08 | E4 = 15/01/2025 23:50 | L8 = 429 | S1 = :00 | 16/01/2025 06:59:00 | 19.95 € |
| EU-09 | E5 = 28/02/2024 23:50 | L9 = 430 | S2 = :59 | 29/02/2024 07:00:59 | 20.00 € |
| EU-10 | E2 = 15/01/2025 10:00 | L10 = 431 | S1 = :00 | 15/01/2025 17:11:00 | 20.00 € |
| EU-11 | E3 = 15/01/2025 00:00 | L11 = 1440 | S2 = :59 | 16/01/2025 00:00:59 | 20.00 € |
| EU-12 | E4 = 15/01/2025 23:50 | L12 = 4320 | S1 = :00 | 18/01/2025 23:50:00 | 60.00 € |
| EU-13 | `stay = null` | – | – | – | `NullPointerException` ("Parking stay cannot be null") |
| EU-14 … EU-19 | EG-1 … EG-6 (section 4.2) | | | | as in section 4.2 |

**Total TU2: 19 test cases.**

### 6.3 TU3 – `ParkingApp` (15 test cases)

The theoretical minimum is max(10, 7) = 10, but under the rule above it rises to 15: the 4 invalid exit
lines (X4–X7) and the 3 valid ones (X1–X3) must be combined with a valid entry line (7 cases), and each of the
8 invalid entry lines needs its own case.

| TC | Entry line | Exit line | Expected console output |
|---|---|---|---|
| EU-UI-01 | U1 | X1 | "Total parking fee: 1.50 €" |
| EU-UI-02 | U1 | X2 | "Error: Exit time cannot be earlier than entry time" |
| EU-UI-03 | U1 | X3 | "Total parking fee: 0.00 €" |
| EU-UI-04 | U1 | X4 | "Error: invalid date/time format. Use dd/MM/yyyy HH:mm." |
| EU-UI-05 | U1 | X5 | "Error: invalid date/time format. Use dd/MM/yyyy HH:mm." |
| EU-UI-06 | U3 | X6 | "Error: invalid date/time format. Use dd/MM/yyyy HH:mm." |
| EU-UI-07 | U3 | X7 | uncaught `java.util.NoSuchElementException: No line found` (stack trace, program aborts) |
| EU-UI-08 | U2 | X1 | "Error: invalid date/time format. Use dd/MM/yyyy HH:mm." |
| EU-UI-09 | U4 | X2 | "Error: invalid date/time format. Use dd/MM/yyyy HH:mm." |
| EU-UI-10 | U5 | X3 | "Error: invalid date/time format. Use dd/MM/yyyy HH:mm." |
| EU-UI-11 | U6 | X1 | "Error: invalid date/time format. Use dd/MM/yyyy HH:mm." |
| EU-UI-12 | U7 | X2 | "Error: invalid date/time format. Use dd/MM/yyyy HH:mm." |
| EU-UI-13 | U8 | X3 | "Error: invalid date/time format. Use dd/MM/yyyy HH:mm." |
| EU-UI-14 | U9 | X1 | "Error: invalid date/time format. Use dd/MM/yyyy HH:mm." |
| EU-UI-15 | U10 | X2 | uncaught `java.util.NoSuchElementException: No line found` (stack trace, program aborts) |

**Each use total: 6 + 19 + 15 = 40 test cases.**

---

## 7. Test cases for pairwise coverage

*Pairwise* coverage requires every pair of values of any two parameters to be visited at least once
(slides 38–39). Following the theory, the test cases are built by combining the values (slide 40); the
result has been verified with **PICT** (see 7.4). The same rule as in section 6 is applied: a pair made of two
invalid values is **not** required (one exception would hide the other); PICT does the same with values marked
with `~`.

### 7.1 Algorithm applied (TU2)

1. **Order** the parameters by number of values, in descending order (as in the table of slide 41):
   Length (12), Entry (5), Exit seconds (2).
2. **Build the table of pairs** to visit for each pair of parameters, removing the invalid–invalid ones:
   Length–Entry: 12 × 5 − 2 (L1–E1, L2–E1) = 58; Length–Seconds: 12 × 2 = 24; Entry–Seconds: 5 × 2 = 10.
   **Total: 92 pairs.**
3. **Lower limit:** each test case visits exactly one Length–Entry pair, so at least **58 test cases** are
   needed (the same reasoning as in slide 39, where 4 × 3 = 12 cases are needed for A × B).
4. **Iterate** over the Length–Entry pairs; for each of them choose the value of Exit seconds that visits the
   highest number of pairs not yet visited (Length–Seconds and Entry–Seconds). On ties, S1 and S2 are alternated.
5. **Finish** when the 92 pairs have been visited, and check that none is missing.

### 7.2 TU2 – `calculate`: pairwise test suite (58 test cases)

The "New pairs" column shows how many pairs not visited before each test case adds; the 92 pairs are covered
in test case PW-58. The resulting exit and the fee can be derived from section 4.2 (exit = entry + Length +
seconds).

| TC | Entry | Length (min) | Exit seconds | New pairs | Covered pairs (cum.) | Expected result |
|---|---|---|---|---|---|---|
| PW-01 | E2 | L1 | S1 | 3 | 3/92 | `NullPointerException` ("Exit time cannot be null") |
| PW-02 | E3 | L1 | S2 | 3 | 6/92 | `NullPointerException` ("Exit time cannot be null") |
| PW-03 | E4 | L1 | S1 | 2 | 8/92 | `NullPointerException` ("Exit time cannot be null") |
| PW-04 | E5 | L1 | S2 | 2 | 10/92 | `NullPointerException` ("Exit time cannot be null") |
| PW-05 | E2 | L2 | S2 | 3 | 13/92 | `IllegalArgumentException` ("Exit time cannot be earlier than entry time") |
| PW-06 | E3 | L2 | S1 | 3 | 16/92 | `IllegalArgumentException` ("Exit time cannot be earlier than entry time") |
| PW-07 | E4 | L2 | S2 | 2 | 18/92 | `IllegalArgumentException` ("Exit time cannot be earlier than entry time") |
| PW-08 | E5 | L2 | S1 | 2 | 20/92 | `IllegalArgumentException` ("Exit time cannot be earlier than entry time") |
| PW-09 | E1 | L3 | S1 | 3 | 23/92 | `NullPointerException` ("Entry time cannot be null") |
| PW-10 | E2 | L3 | S2 | 2 | 25/92 | 0.00 € |
| PW-11 | E3 | L3 | S1 | 1 | 26/92 | 0.00 € |
| PW-12 | E4 | L3 | S2 | 1 | 27/92 | 0.00 € |
| PW-13 | E5 | L3 | S1 | 1 | 28/92 | 0.00 € |
| PW-14 | E1 | L4 | S2 | 3 | 31/92 | `NullPointerException` ("Entry time cannot be null") |
| PW-15 | E2 | L4 | S1 | 2 | 33/92 | 0.00 € |
| PW-16 | E3 | L4 | S2 | 1 | 34/92 | 0.00 € |
| PW-17 | E4 | L4 | S1 | 1 | 35/92 | 0.00 € |
| PW-18 | E5 | L4 | S2 | 1 | 36/92 | 0.00 € |
| PW-19 | E1 | L5 | S1 | 2 | 38/92 | `NullPointerException` ("Entry time cannot be null") |
| PW-20 | E2 | L5 | S2 | 2 | 40/92 | 0.00 € |
| PW-21 | E3 | L5 | S1 | 1 | 41/92 | 0.00 € |
| PW-22 | E4 | L5 | S2 | 1 | 42/92 | 0.00 € |
| PW-23 | E5 | L5 | S1 | 1 | 43/92 | 0.00 € |
| PW-24 | E1 | L6 | S2 | 2 | 45/92 | `NullPointerException` ("Entry time cannot be null") |
| PW-25 | E2 | L6 | S1 | 2 | 47/92 | 0.00 € |
| PW-26 | E3 | L6 | S2 | 1 | 48/92 | 0.00 € |
| PW-27 | E4 | L6 | S1 | 1 | 49/92 | 0.00 € |
| PW-28 | E5 | L6 | S2 | 1 | 50/92 | 0.00 € |
| PW-29 | E1 | L7 | S1 | 2 | 52/92 | `NullPointerException` ("Entry time cannot be null") |
| PW-30 | E2 | L7 | S2 | 2 | 54/92 | 0.05 € |
| PW-31 | E3 | L7 | S1 | 1 | 55/92 | 0.05 € |
| PW-32 | E4 | L7 | S2 | 1 | 56/92 | 0.05 € |
| PW-33 | E5 | L7 | S1 | 1 | 57/92 | 0.05 € |
| PW-34 | E1 | L8 | S2 | 2 | 59/92 | `NullPointerException` ("Entry time cannot be null") |
| PW-35 | E2 | L8 | S1 | 2 | 61/92 | 19.95 € |
| PW-36 | E3 | L8 | S2 | 1 | 62/92 | 19.95 € |
| PW-37 | E4 | L8 | S1 | 1 | 63/92 | 19.95 € |
| PW-38 | E5 | L8 | S2 | 1 | 64/92 | 19.95 € |
| PW-39 | E1 | L9 | S1 | 2 | 66/92 | `NullPointerException` ("Entry time cannot be null") |
| PW-40 | E2 | L9 | S2 | 2 | 68/92 | 20.00 € |
| PW-41 | E3 | L9 | S1 | 1 | 69/92 | 20.00 € |
| PW-42 | E4 | L9 | S2 | 1 | 70/92 | 20.00 € |
| PW-43 | E5 | L9 | S1 | 1 | 71/92 | 20.00 € |
| PW-44 | E1 | L10 | S2 | 2 | 73/92 | `NullPointerException` ("Entry time cannot be null") |
| PW-45 | E2 | L10 | S1 | 2 | 75/92 | 20.00 € |
| PW-46 | E3 | L10 | S2 | 1 | 76/92 | 20.00 € |
| PW-47 | E4 | L10 | S1 | 1 | 77/92 | 20.00 € |
| PW-48 | E5 | L10 | S2 | 1 | 78/92 | 20.00 € |
| PW-49 | E1 | L11 | S1 | 2 | 80/92 | `NullPointerException` ("Entry time cannot be null") |
| PW-50 | E2 | L11 | S2 | 2 | 82/92 | 40.00 € |
| PW-51 | E3 | L11 | S1 | 1 | 83/92 | 20.00 € |
| PW-52 | E4 | L11 | S2 | 1 | 84/92 | 20.00 € |
| PW-53 | E5 | L11 | S1 | 1 | 85/92 | 20.00 € |
| PW-54 | E1 | L12 | S2 | 2 | 87/92 | `NullPointerException` ("Entry time cannot be null") |
| PW-55 | E2 | L12 | S1 | 2 | 89/92 | 80.00 € |
| PW-56 | E3 | L12 | S2 | 1 | 90/92 | 60.00 € |
| PW-57 | E4 | L12 | S1 | 1 | 91/92 | 60.00 € |
| PW-58 | E5 | L12 | S2 | 1 | 92/92 | 60.00 € |

Plus `stay = null` and EG-1 … EG-6, which are outside the model: **total TU2: 65 test cases.**

### 7.3 TU1 and TU3 (two parameters)

With only **two parameters**, pairwise coverage is the same as all combinations (every test case is one pair),
minus the invalid–invalid pairs:

* **TU1 – `ParkingStay`:** 12 − 3 (T1 with X1, X2, X3) = **9 test cases**: T2 with X1…X6, and T1 with X4, X5, X6.
  Expected results as in section 6.1 (every case with T1 → `NullPointerException` "Entry time cannot be null").
* **TU3 – `ParkingApp`:** 70 − 8 × 4 (invalid entry lines × invalid exit lines) = **38 test cases**:

| Entry line \ Exit line | X1 | X2 | X3 | X4 | X5 | X6 | X7 |
|---|---|---|---|---|---|---|---|
| U1 | PU-01 | PU-02 | PU-03 | PU-04 | PU-05 | PU-06 | PU-07 |
| U3 | PU-08 | PU-09 | PU-10 | PU-11 | PU-12 | PU-13 | PU-14 |
| U2 | PU-15 | PU-16 | PU-17 | - | - | - | - |
| U4 | PU-18 | PU-19 | PU-20 | - | - | - | - |
| U5 | PU-21 | PU-22 | PU-23 | - | - | - | - |
| U6 | PU-24 | PU-25 | PU-26 | - | - | - | - |
| U7 | PU-27 | PU-28 | PU-29 | - | - | - | - |
| U8 | PU-30 | PU-31 | PU-32 | - | - | - | - |
| U9 | PU-33 | PU-34 | PU-35 | - | - | - | - |
| U10 | PU-36 | PU-37 | PU-38 | - | - | - | - |

Expected output of each group:

| Group of cases | Expected console output |
|---|---|
| U1 + X1 | "Total parking fee: 1.50 €" |
| U1 + X2 | "Error: Exit time cannot be earlier than entry time" |
| U1 + X3 | "Total parking fee: 0.00 €" |
| U3 + X1, X2, X3 | "Total parking fee: 6440.00 €" (every exit X1-X3 is later than 29/02/2024 10:00) |
| U1/U3 + X4, X5, X6 | "Error: invalid date/time format. Use dd/MM/yyyy HH:mm." |
| U1/U3 + X7 | uncaught `java.util.NoSuchElementException: No line found` (stack trace, program aborts) |
| U2, U4-U9 + X1-X3 | "Error: invalid date/time format. Use dd/MM/yyyy HH:mm." (the exit line is never parsed) |
| U10 + X1-X3 | uncaught `java.util.NoSuchElementException: No line found` (stack trace, program aborts) |

**Pairwise total: 9 + 65 + 38 = 112 test cases.**

### 7.4 Verification with PICT

The models are in `docs/pict/` (`parking_calculate.pict`, `parking_stay.pict`, `parking_app.pict`) and were run
with PICT (built from `github.com/microsoft/pict`; command `pict <model>.pict`). Invalid values are prefixed
with `~`.

| Model | Test cases (our algorithm) | Test cases (PICT) | Pairs visited |
|---|---|---|---|
| `parking_calculate.pict` (TU2) | 58 | 58 (`parking_calculate_output.txt`) | 92 / 92 in both suites (checked with a script) |
| `parking_stay.pict` (TU1) | 9 | 9 (`parking_stay_output.txt`) | 9 / 9 |
| `parking_app.pict` (TU3) | 38 | 38 (`parking_app_output.txt`) | 38 / 38 |

PICT orders the cases differently, but gives the same number of test cases, which is the minimum of 7.1.3.

---

## 8. Decision coverage

Decision coverage is met when **every decision evaluates to true and to false at least once** (slide 22).
Decisions of the code (including the ones hidden in library calls, since they also create branches):

| Id | Location | Decision |
|---|---|---|
| D1 | `ParkingFeeCalculator.java:24` | `stay == null` (inside `Objects.requireNonNull`) |
| D2 | `ParkingFeeCalculator.java:32` | `current.isBefore(exit)` (loop `while`) |
| D3 | `ParkingFeeCalculator.java:34` | `exit.isBefore(nextDay)` (ternary operator: the segment ends at the exit or at midnight) |
| D4 | `ParkingFeeCalculator.java:37` | `segmentMinutes <= freeMinutesRemaining` (inside `Math.min`) |
| D5 | `ParkingFeeCalculator.java:44` | `dailyAmount.compareTo(DAILY_LIMIT) > 0` |
| D6 | `ParkingStay.java:14` | `entryTime == null` (inside `Objects.requireNonNull`) |
| D7 | `ParkingStay.java:15` | `exitTime == null` (inside `Objects.requireNonNull`) |
| D8 | `ParkingStay.java:17` | `exitTime.isBefore(entryTime)` |
| D9 | `ParkingApp.java:27/30/37` | parsing a line throws `DateTimeParseException` (handler of line 37) |
| D10 | `ParkingApp.java:39` | the domain throws `IllegalArgumentException` or `NullPointerException` (handler of line 39) |

Proposed test suite (T = true, F = false; the loop decisions are evaluated once for each iteration):

| TC | Input | Expected result | D1 | D2 | D3 | D4 | D5 | D6 | D7 | D8 |
|---|---|---|---|---|---|---|---|---|---|---|
| DC-1 | `calculate(null)` | `NullPointerException` ("Parking stay cannot be null") | T | – | – | – | – | – | – | – |
| DC-2 | 15/01/2025 23:50 → 16/01/2025 00:21 (E4, L7, S1) | 0.05 € | F | T, T, F | F, T | T, F | F, F | F | F | F |
| DC-3 | 15/01/2025 10:00 → 16/01/2025 10:00 (E2, L11, S1) | 40.00 € | F | T, T, F | F, T | F, F | T, T | F | F | F |
| DC-4 | `new ParkingStay(null, 15/01/2025 10:00)` | `NullPointerException` ("Entry time cannot be null") | – | – | – | – | – | T | – | – |
| DC-5 | `new ParkingStay(15/01/2025 10:00, null)` | `NullPointerException` ("Exit time cannot be null") | – | – | – | – | – | F | T | – |
| DC-6 | `new ParkingStay(15/01/2025 10:00, 15/01/2025 09:59)` | `IllegalArgumentException` ("Exit time cannot be earlier than entry time") | – | – | – | – | – | F | F | T |

Trace of DC-2: 1st iteration [23:50, 00:00): 10 min ≤ 30 free (D4 = T), 0.00 €; 2nd iteration [00:00, 00:21):
21 min > 20 free remaining (D4 = F), 1 minute charged = 0.05 €. Trace of DC-3: 1st iteration [10:00, 00:00):
840 − 30 = 810 min · 0.05 = 40.50 > 20 (D5 = T) → 20 €; 2nd iteration [00:00, 10:00): 600 · 0.05 = 30 > 20 → 20 €.

For **TU3** (D9, D10), integration level:

| TC | Entry line | Exit line | Expected output | D9 | D10 |
|---|---|---|---|---|---|
| DC-7 | U1 `15/01/2025 10:00` | X1 `15/01/2025 11:00` | "Total parking fee: 1.50 €" | F | F |
| DC-8 | U2 `15-01-2025 10:00` | (not read) | "Error: invalid date/time format. Use dd/MM/yyyy HH:mm." | T | – |
| DC-9 | U1 `15/01/2025 10:00` | X2 `15/01/2025 09:59` | "Error: Exit time cannot be earlier than entry time" | F | T |

**Decision coverage: 9 test cases**, which reach 100% of the decisions of TU1 and TU2 (each decision is T and F).
In TU3, the `NullPointerException` part of the handler of line 39 can **not** be reached from the console, since
`LocalDateTime.parse` never returns `null`, so the domain never receives a null value from `ParkingApp`.

---

## 9. MC/DC coverage

MC/DC is met when every possible value of each condition determines the result of the decision at least once,
with the minimum number of test cases (slide 27). It is stronger than condition coverage (slide 23) and
condition/decision coverage (slides 24–25), and cheaper than multiple condition coverage (slide 26).

### 9.1 Decisions of the code (D1–D8)

Each decision D1–D8 contains **a single condition** (there are no `&&` / `||` operators in the code). With one
condition, the condition always determines the decision, so MC/DC needs n + 1 = 2 cases per decision (the condition
T and F), which is exactly decision coverage. **The suite DC-1 … DC-6 of section 8 already reaches MC/DC** for
TU1 and TU2.

### 9.2 Composite decision of the specification: validation of the stay

The statement says that an exception must be thrown "if the exit time is earlier than the entry time, or if null
objects are passed". This is a decision with 3 conditions that the code implements as three consecutive checks
(lines 14, 15, 17):

> **Exception = A ∨ B ∨ C**, where A: `entryTime == null`, B: `exitTime == null`, C: `exitTime.isBefore(entryTime)`

Truth table with the dominant conditions (format of slide 27):

| # | A | B | C | A ∨ B ∨ C | Dominant condition | Selected |
|---|---|---|---|---|---|---|
| 1 | T | T | T | T | – | |
| 2 | T | T | F | T | – | |
| 3 | T | F | T | T | – | |
| 4 | T | F | F | T | A | ✔ |
| 5 | F | T | T | T | – | |
| 6 | F | T | F | T | B | ✔ |
| 7 | F | F | T | T | C | ✔ |
| 8 | F | F | F | F | A, B, C | ✔ |

Rows 1, 2, 3 and 5 are not feasible in the code: C cannot be evaluated when one of the dates is `null`, and the
checks are evaluated in order with short-circuit (when A is true, the constructor ends and B and C are not
evaluated). The 4 selected rows (n + 1 = 4) show the independent effect of each condition:

| TC | Row | entryTime | exitTime | Expected result |
|---|---|---|---|---|
| MCDC-1 | 8 (F, F, F) | 15/01/2025 10:00 | 15/01/2025 10:00 | object created; `calculate` → 0.00 € |
| MCDC-2 | 4 (T, F, F) | null | 15/01/2025 10:00 | `NullPointerException` ("Entry time cannot be null") |
| MCDC-3 | 6 (F, T, F) | 15/01/2025 10:00 | null | `NullPointerException` ("Exit time cannot be null") |
| MCDC-4 | 7 (F, F, T) | 15/01/2025 10:00 | 15/01/2025 09:59 | `IllegalArgumentException` ("Exit time cannot be earlier than entry time") |

Pairs that show independence: A → (MCDC-1, MCDC-2); B → (MCDC-1, MCDC-3); C → (MCDC-1, MCDC-4).

### 9.3 Composite decision in `ParkingApp`: the multi-catch handler

The handler of line 39, `catch (IllegalArgumentException | NullPointerException e)`, is the decision
**P ∨ Q** (P: the exception is an `IllegalArgumentException`, Q: it is a `NullPointerException`).

| # | P | Q | P ∨ Q | Dominant condition | Selected | Test case |
|---|---|---|---|---|---|---|
| 1 | T | T | – (impossible: an exception has only one class) | – | | |
| 2 | T | F | T | P | ✔ | DC-9 (U1, X2) → "Error: Exit time cannot be earlier than entry time" |
| 3 | F | T | T | Q | ✔ | **not feasible from the console** (see section 8) |
| 4 | F | F | F | P, Q | ✔ | DC-7 (U1, X1) → "Total parking fee: 1.50 €" |

MC/DC for this decision is **not achievable** with the console as the only input: condition Q can never be true
from `ParkingApp`. It can only be reached by isolating `main` from the domain (for example, injecting a calculator
that throws `NullPointerException`), which the current design does not allow.

**MC/DC total: 10 distinct test cases**: DC-1 … DC-9 plus MCDC-1 (MCDC-2, MCDC-3 and MCDC-4 have the same
values as DC-4, DC-5 and DC-6; they are listed again only to show the selected rows of the table).
