## **Experiment 7: Top-Down, Bottom-Up and CYK Parsing**

**A. Top-Down Parsing**

1. Define grammar rules and input sentence.
2. Start parsing from the start symbol S.
3. Expand grammar rules recursively.
4. Match terminals with input words.
5. Check whether the complete sentence is accepted.

**B. Bottom-Up Parsing**

1. Define grammar rules and initialize an empty stack.
2. Read input words one by one and push them onto the stack.
3. Reduce matching words or symbols using grammar rules.
4. Continue until all words are processed.
5. Check whether the stack contains the start symbol S.

**C. CYK Parsing**

1. Define grammar rules in Chomsky Normal Form (CNF).
2. Create an empty parsing table.
3. Match individual words with grammar rules.
4. Combine smaller word groups to form larger groups.
5. Check whether the start symbol S appears in the final table.

**Exam tip:** For Experiment 7, remember the three main differences:

| Algorithm | Main concept                           |
| --------- | -------------------------------------- |
| Top-Down  | Starts from S and expands rules        |
| Bottom-Up | Starts from words and reduces to S     |
| CYK       | Uses a table to combine smaller groups |
