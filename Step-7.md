Add support for the program to run into two modes (alternative - split program into two programs):

* "Learning" when the program parses text and stores results (with counts/probabilities) into some intermediate file (let's call it "model")
* "Generation" when program loads "model" and ready to generate text based on inputs

**Step 7a** increase the number of characters taken into account to 10 (or 15)