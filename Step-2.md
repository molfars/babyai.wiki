Write a program that for given text will provide statistics of the letters that goes *immediately* after some given letter.

E.g. for `Hello, people of the world!` and `e` it will produce:

```
a: 0
..
l: 1
o: 2
...
w: 1
```

Explanation: 

$$H{\color{red}e}{\color{green}l}lo,{\text{ }}p{\color{red}e}{\color{green}o}pl{\color{red}e}{\text{ }}{\color{green}o}f{\text{ }}th{\color{red}e}{\text{ }}{\color{green}w}orld!$$

After each `e` there are: one `l`, two `o` and one `w`

