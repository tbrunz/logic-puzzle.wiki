## Algorithms for the Logic Puzzle Application

I used to solve logic puzzles like the famous "Zebra Puzzle" for fun when I was in high school; they were usually included in popular paperback "puzzle books".  I did this "to pass the time" but it turns out that it was also good training.  From this experience, I learned some basic strategies for how to solve these kinds of puzzles.  That experience is what I began with in designing a Pharo application that could help me help find solutions to logic puzzles in general.  I intentionally did not Google `algorithms to solve zebra puzzle`, because I didn't want to be spoon-fed a solution, and because the fun in this for me was partly to develop the algorithms myself, and partly to realize them in Pharo to create a working application.  I wanted the challenge.

Logic puzzles like the Zebra Puzzle are also known as 'constraint satisfaction problems' in general, and are based on having a set of **M** Attributes, each of which has a set of **N** possible Properties.  (For example, the Attribute of `Nationality` might have the possible Properties of `Norwegian`, `Englishman`, `Ukrainian`, and `Spaniard`.)  The goal is to determine collections of Property match-ups, where the relationships between Properties satisfy a given set of imposed constraints.  Each collection of associated Properties "consumes" one Property per Attribute.  Note that for this to work smoothly, all Attributes must have the same number of Properties.

### An Example

A simple example helps to illustrate: Suppose you have 3 Attributes (M=3), each 
with 3 Properties (N=3).  These might be:
- Attribute `Nationality` = { Norwegian, Ukrainan, Japanese },
- Attribute `Beverage` = { Water, Coffee, Tea }
- Attribute `Pet` = { Zebra, Snails, Dog }

A set of constraint rules is provided as part of the puzzle, which themselves provide information; for example, "The Norwegian owns the Zebra".  This rule excludes the `Ukrainian` and the `Japanese` from owning the `Zebra`.  Similarly, "The person who drinks tea lives next to the dog owner" implies that the tea drinker does not own the dog/the dog owner does not drink tea.  Puzzles are designed to provides the minimum number of clues that imply one possible solution free of contradictions.  The goal of the puzzle is to find that unique solution.

In this example, the solution set might be:
- { Norwegian, Tea, Zebra }
- { Ukrainian, Coffee, Dog }
- { Japanese, Water, Snails }

In this way, one Property of each Attribute is paired with one Property of all the remaining Attributes.  There will be one unique combination that satisfies all the rules of the puzzle.

### Strategies for Solving 

One useful strategy to solve these kinds of puzzles in general is to represent the structure of the problem space as a set of matrices.  Each matrix is formed by pairing two Attributes (e.g., `Nationality` and `Pet`), with the Properties of one as rows and the Properties of the other as columns.  Since each Attribute has **N** Properties, this implies a an **NxN** matrix that relates all the Properties of the first Attribute with all the Properties of the second Attribute: each element of the matrix (or 'Truth Table') is a Property-Property relationship.

Initially, each Property Relationship in a Truth Table is `Unknown`, because the solution is unknown.  A solved puzzle would have every Property Relationship resolved to either `Matched` or `Excluded`.  In the above example, The Property Relationships of the Truth Table relating `Nationality` with `Pet` will show matches between Properties `Norwegian` & `Zebra`, between `Ukrainian` & `Dog`, and between `Japanese` & `Snails`.  All other Property Relationships in that Truth Table would be marked `Excluded`: The `Ukrainian` does not own the `Zebra`, so the `Ukrainian`-`Zebra` relationship is excluded from being a potential (or actual) match.

As the puzzle is progressively (iteratively) solved, these Unknown TT 'cells' will be changed by the puzzle solver to become either `Matched` or `Excluded`, all based on deductions and inferences that can be logically made from the set of puzzle rules.  Some direct deductions can be determined from a fundamental rule: No Property may appear in more than one solution set (e.g., `Coffee` may not be the drink associated with `Norwegian` or `Japanese` if it is already associated with `Ukrainian`).  This means there will always be exactly **N** Matches in every Truth Table: One per row for every row and one per column for every column. 

### Constraint Rules

Some puzzle constraints specify matches between Properties (e.g., "The Norwegian lives in the yellow house"), while some specify exclusions between Properties (e.g., "The Ukrainian does not drink water").  Others require some inference to determine relationships that may not be obvious -- or even intuitive.

The given constraints, combined with the general rules that consistent Truth Tables must adhere to allows you to make deductions: The puzzles are "fully constrained": If the `Norwegian` lives in the yellow house, for example, then no other nationality has a yellow house.  And the `Norwegian` has no other house color.  So you can confidently mark `Excluded` in the `Yellow` row for all other nationality Properties, and mark `Excluded` in the `Norwegian` column for all other color Properties.  If this produces a conflict, you have an inconsistent puzzle -- or YOU made a deduction/inference mistake!  (Which is surprisingly easy to do...)

We can then formalize such deductive strategies: If the Property Relationships of a Truth Table are marked `Excluded` for **N-1** rows in a given column, or for **N-1** columns in a given row, then the deduction that follows states that the remaining `Unknown` element in that row or column must therefore be `Matched`, and can then be marked as such.  Similarly, if a `Matched` Relationship Property has been previously determined, then the remaining columns of its row, as well as the remaining rows of its column, can be all be deduced and marked as `Excluded`.

Determining a `Matched` Property Relationship can lead to deducing `Excluded` PRs, which can lead to deducing `Matched` PRs, which can lead to deducing `Excluded` PRs, and so forth.  In simple puzzles, this may be sufficient to solve the entire puzzle.  More difficult puzzles cannot be solved with only these deductions -- which is intentional; simple puzzles are not very challenging and therefore not very interesting.

### Collections of Truth Tables

All possible sets of two Attributes can be generated as above, with the above strategies (plus others) applied to them, iteratively, until a complete solution is found.  At that point, all elements of all Attribute-Attribute Truth Tables will be marked either `Matched` or `Excluded` -- all of the `Unknowns` will have been resolved.

And, as expected, a good puzzle will force the puzzle solver, in finding the solution, to make inferences from the dependencies that exist _between_ Truth Tables.  One such complex dependency exists between 3 related Truth Tables as follows.

If you have 3 Attributes, it is possible to make 3 unique Attribute pairings (which, as we've seen above, implies an Attribute-Attribute Truth Table of Property Relationships).  Let's say you have **A**, **B**, and **C** Attributes, and the Truth Tables for them are therefore **A-B**, **B-C**, and **C-A**.  Pick (arbitrarily) one of these Attributes to be what we might call the "common Attribute".

In our case, let's allow Attribute **A** to be our 'common' Attribute.  Note that two of the Attribute Relationships have **A** as part of them: **A-B** and **C-A**.  The remaining two Attributes, **B** & **C**, form their own relationship, **B-C**.

From this an inference can be made: We first examine the Truth Table for **B-C**, and find all the 'Matched' Property Relationships it has (the ones that we have determined by this point).  For notational purposes, let **A[i]** denote "the i'th Property of Attribute **A**", and therefore **A[i]-B[j]** denotes "the Property Relationship between **A[i]** and **B[j]**". 

Then we can say that there exists a set of **(i,j)** such that **B[i]-C[j]** are all `Matched` Property Relationships for Attributes **B** & **C**.  (E.g., if **B**=`Nationality` & **C**=`Pet`, and **i**=`Norwegian` & **j**=`Zebra`, then this is `Matched` -- we will need this **(i,j)** for the next step.)

It turns out (and you can do some pencil & paper work to verify it for yourself) that if **B[i]-C[j]** is a `Matched` relationship, then the following _must_ hold:

for **k**=**1..N** (where **N** = the number of Properties per Attribute in the puzzle),  
**A[k]-B[i]** = **C[j]-A[k]**

for which, as you are solving the puzzle, you have several cases (and in the following, let the term "state" mean "the current determination of the Property Relationship"):

1. The state of **A[k]-B[i]** equals the state of **C[j]-A[k]**,
2. Both states are known (`Matched` or `Excluded`) but are NOT equal, 
3. Either one state, but not both, are `Unknown`.

For case **1**, there's nothing you can conclude, and therefore nothing to do.  For case **2**, you have found (or you created) an inconsistency.  For case **3**, you have inferred something: You can change the value of the one `Unknown` state to match the state of the known Property Relationship.  (I.e., you've generated new information.)

### Solving the Puzzles

All of the above suggests an overall strategy to take to solve these puzzles:

- Assemble a set of Attribute Relationship Truth Tables,
- Use the given 'rules' to mark `Matched` and `Excluded` where they indicate,
- Iterate:
    - Examine each TT to deduce exclusions implied by matches,
    - Examine each TT to deduce matches implied by **N-1** exclusions, 
    - Examine each "Trio of Relationships" to make inferences.

You need to do one more thing: decide when you're done iterating.  Therefore, each time you make a deduction or inference that allows you to "add information to an Attribute Relationship Truth Table" -- by changing an `Unknown` state to `Matched` or `Excluded` state -- you set a boolean for that Truth Table, such as `isModified: true`.

So you make one iteration pass through all Truth Tables and Trios of TTs, then check if any modifications were made.  If so, then it's likely that there are new opportunities to make additional deductions and inferences with the new information that was added, so loop and perform another iteration.  When you reach the point where no modifications were made, you're done iterating.

Finally, when there are no more `Unknowns` in any of the matrices, the puzzle is solved. 

### Additional Considerations

It turns out that for more difficult logic puzzles, there will still be some `Unknowns` remaining after the above strategies are applied.  This is because additional, and more sophisticated, analysis algorithms are required.

The Zebra Puzzle is made more difficult by not only having 6 Attributes and 5 Properties, but also because they "throw us a curve ball": Some of the rules introduce "ordering dependencies" that are more difficult to reason with, and more difficult to work with in code.

And it is for these cases that I still need to create one or more additional algorithm(s) for analysis, and determine how to code them once I have.  Until then, it's possible to examine the "intermediate" Truth Tables as rules are added and analyzed, it at least becomes much easier (for a human) to 'see' the additional rules that are implied by the partially-complete puzzle.  These "inferred rules" can then be added to the rule set (which then makes the puzzle-solving Pharo application an interactive application), and the engine can iterate again.

The Zebra Puzzle is difficult, because the "bookkeeping" aspect of doing this by pencil & paper makes it VERY easy to make a mistake -- and it's equally difficult to backtrack and spot/fix mistakes.  It's often easier to just start over!

-----