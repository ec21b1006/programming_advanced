# Pseudo Random Number Generator (PRNG)

## Why we need it?

With the advent of computers, programmers recognized the need for a means of introducing randomness into a computer program. However, surprising as it may seem, it is difficult to get a computer to do something by chance as computer follows the given instructions blindly and is therefore completely predictable. It is not possible to generate truly random numbers from deterministic thing like computers so PRNG is a technique developed to generate random numbers using a computer.

## How PRNG works?

Linear Congruential generator is most common and oldest algorithm. 

**Characteristics of PRNG**

- **Efficient:** PRNG can produce many numbers in a short time and is advantageous for applications that need many numbers
- **Deterministic:** A given sequence of numbers can be reproduced at a later date if the starting point in the sequence is known.Determinism is handy if you need to replay the same sequence of numbers again at a later stage.
- **Periodic:** PRNGs are periodic, which means that the sequence will eventually repeat itself. While periodicity is hardly ever a desirable characteristic, modern PRNGs have a period that is so long that it can be ignored for most practical purposes

**Widely used PRNG algorithms** : <ins>Lagged Fibonacci generators</ins>, <ins>linear feedback shift registers</ins>, <ins>Blum Blum Shub</ins>

&nbsp;