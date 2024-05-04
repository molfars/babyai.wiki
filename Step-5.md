Modify the program that it will take into account not just the current letter, but, maybe, previous as well if there is any count for that two letter combination.

For example, if we have "Hello, Molly - young princess! " and we start with "e": 

1. The next letter _can_ be "l"
2. After that we have "el" and for these two letters, only "l" goes, so we _should_ add "l" giving "ell". 
3. Next, we have "l" with another "l" before that. But after "ll" there could be either "o" or "y", so the program can choose one of them, let it be "y" giving us "elly".
4. We have  "ly" and the only next possible letter is "y", giving us "ellyy"
5. But we don't have "yy" in our text, so we choose letters that goes after "y" - it is either another "y" or "o". Let it be "o" giving "ellyyo"
6. We have "yo", so the next letter is "u", giving us "ellyyyou"

...
and so on until we get 100 characters or "terminal" character (the one that has no other letter after it)

**Step 5a**: Add space (" ") to list of valid characters.

