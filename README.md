# Day-6-Manual

Equivalence Partitioning (EP):
------------------------------
Equivalence Partitioning is a technique where the input domain is divided into groups (partitions) of equivalent data. One value from each partition is selected for testing.

-Inputs are divided into:
      * Valid partitions
      * Invalid partitions
-Only one representative value is tested from each partition.
-Reduces number of test cases.
 
Example (Age Validation(20-60)):
--------------------------------
  * Valid partition   : 20–60  →  Example: 45
  * Invalid partition : 0–19   →  Example: 15
  * Invalid partition : 61+    →  Example: 70

Range input     → 1 valid + 2 invalid 
Specific value  → 1 valid + 2 invalid
Set input       → 1 valid + 1 invalid
Boolean         → 1 valid + 1 invalid

Boundary Value Analysis (BVA):
------------------------------
Boundary Value Analysis is a technique that focuses on testing minimum and maximum limits of input values because defects often occur at boundaries.

Test values at:
  * Minimum
  * Just above minimum
  * Just below maximum
  * Maximum
Covers both valid and invalid boundaries

Example (Age 18–60):
-------------------
  17 (below minimum)  - Invalid
  18 (minimum)        - Valid
  19 (above minimum)  - Valid
  59 (below maximum)  - Valid
  60 (maximum)        - Valid
  61 (above maximum)  - Invalid

* Errors usually occur at extreme values
* Helps detect off-by-one errors
* Check:
     - Minimum
     - Just above minimum
     - Nominal value
     - Just below max
     - Maximum
       
2.State Transition Technique:
-----------------------------
State Transition Testing is a black-box testing technique used to verify system behavior when it moves from one state to another based on inputs/events.

Core Concepts:
--------------
  State      →  Condition of system (e.g., Logged In, Logged Out)
  Event      →  Input/action (e.g., enter password)
  Transition →  Movement between states
  Action     →  System response

How It Works:
------------
 1. Model system using:
      * State diagram
      * State table
 2. Design test cases for:
      * Valid transitions
      * Invalid transitions
      * Sequence of events
 3. Execute tests and verify behavior

Example (Login System):
-----------------------
- States:
    * Unauthenticated
    * Authenticated
    * Account Locked
- Transitions:
    * Correct credentials              → Authenticated
    * Wrong credentials multiple times → Account Locked

Benefits:
---------
  * Ensures correct behavior across states.
  * Identifies transition-related defects.
  * Useful for complex workflows.
