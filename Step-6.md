In this step we take into account up to 5 characters the same way as in the previous step.

Let input be not a single character but any text (but only the last 5 characters matter).

So, if input is "hello, people!", we try to find next character(s) that goes after "people", if no, then we try to find characters that goes after "eople", then "ople", then "ple", "le" and if no, then after "e". If we find some possible characters for a longer part, we should take them (even if it is only 1 possible character).

**Step 6a** add punctuation characters to the list of possible characters (`.,!?`)