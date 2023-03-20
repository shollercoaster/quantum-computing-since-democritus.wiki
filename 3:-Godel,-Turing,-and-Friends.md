SUMMARY:

- godel's completeness theorem: if a set of statements is a direct application of first order logic, if they do follow in the model pinned down by those statements, then you can prove them by using first order logic alone. Even if they're inconsistent, you can prove that as well. 

- proof: “extracting semantics from syntax.” make things up as you go! if inconsistent, then the inconsistency comes from original axioms too.

- application: lowenheim-skolem theorem: if a countable theory has a model, then that model is also countably infinite. (you can only make steps up to a countable infinite time!)

- godel's incompleteness theorem: for a computable (finite axioms), consistent(no contradictions) set of axioms, there's a true statement within those axioms which cannot be proven from those axioms.

- proof: 30 pages using prime numbers vs 2 pages

- godel encoding (this statement cannot be proven from the axioms) vs scott's friend's method of accessing elements in arrays

- TURING SCENE: computer used to mean a woman

- machine computer needed to read symbols off a tape and modify based on instructions
- assume: machine reads 1 symbol at a time, and is able to go back and forth on the tape. (its able to halt)
- how does computer know when to halt? According to Turing, this decision should
depend only on two pieces of information: (1) the symbol currently
being read, and (2) the machine’s current “internal configuration”
or “state.” 
- Based on its internal state and the symbol currently being
read, the machine should (1) write a new symbol in the current square,
overwriting whatever symbol is there, (2) move backward or forward
one square, and (3) switch to a new state or halt.
- number of possible states should be finite (for a physically realizable machine).
-important conclusion: universal computers exist.
- another result: halting problem unsolvable.

- incompleteness vs completeness


- ζ(s) = 1 + 1/2s + 1/3s + 1/4s + ...

