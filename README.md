# Posets whose promotion Markov chain has linear eigenvalues

By Dylan Ireland, December 2026. Not peer reviewed. Corrections are welcome: please open an issue.

The paper is on Hexagon: [hexagon:2612.10461](https://hexagonmath.org/2612.10461).

Some books stand on a shelf, and there are rules of the form "this book has to stand left of that one". Again and
again a book is picked at random and moved to the right as far as the rules allow. In 2014 A. Ayyer, S. Klee and
A. Schilling asked for which sets of rules the eigenvalues of this process have the simplest possible form [1, 2].
The paper in this repository, [paper.tex](paper.tex), answers the question.

## The process

The rules must not contradict each other. Mathematicians call such a set of rules a partially ordered set, or
poset, and an order of the books that obeys all rules a linear extension.

Every book p has a probability x_p of being picked. The picked book walks to the right by changing places with its
neighbors. If its next neighbor has to stay right of it, then it stops there, and the neighbor walks on instead.

An example with four books and the rules "1 left of 3", "1 left of 4" and "2 left of 3":

| Shelf | What happens |
| --- | --- |
| 1 2 4 3 | book 1 is picked and passes book 2 |
| 2 1 4 3 | book 1 must not pass book 4, so it stops, and book 4 walks on |
| 2 1 3 4 | book 4 has passed book 3 and is at the end |

## The question

The probabilities of all moves form a square table with one row for every allowed order of the books. Its
eigenvalues tell how the process behaves in the long run. Without rules they are known to be very simple: each of
them is the sum of some of the probabilities x_p. In the example above they are

    x_1 + x_2 + x_3 + x_4,   x_3 + x_4,   x_3,   0   and   -x_1.

This is still simple, but now a minus sign occurs. For other sets of rules the eigenvalues are zeros of
complicated polynomials. For which sets of rules is every eigenvalue a sum of multiples of the probabilities? In
short: when are the eigenvalues linear?

## The answer

Call two books a twin pair if the rules do not say, directly or through a chain of rules, which of them comes first,
but some third book has to stand left of both. The answer is:

> All eigenvalues are linear if and only if no book belongs to two different twin pairs.

In the example, 3 and 4 are the only twin pair. The smallest sets of rules that fail have four books: "1 left of 2,
3 and 4", where 2, 3, 4 form three overlapping twin pairs, and "1 left of 2, 2 left of 3, 1 left of 4", where 4 is
in a twin pair with 2 and with 3. Every other set of rules that fails contains one of these two or a third one
with five books. The paper says exactly what "contains" means here.

The paper also has a formula that tells how often each eigenvalue occurs. All multiples that occur are 0, 1 and -1.
This proves two parts of a conjecture in [2]. A third part of it was known to be false [3], and the paper has the
corrected statement. A conjecture in [3] about sets of rules with only two books on the receiving side is also a
special case.

| Number of books | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| sets of rules | 1 | 2 | 5 | 16 | 63 | 318 | 2045 | 16999 |
| with linear eigenvalues | 1 | 2 | 5 | 14 | 41 | 129 | 415 | 1382 |

Sets of rules that differ only by the names of the books count once.

## The idea of the proof

Do several moves in a row, and count the orders of the shelf that are the same afterwards as before. If no book is in
two twin pairs, then this number depends only on how often each book was picked, and not on the order of the picks.
Everything about the eigenvalues can be computed from these numbers.

For the other direction, take a set of rules with linear eigenvalues and a group of books without gaps: if the rules
force some book to stand between two books of the group, then it belongs to the group too. Remove all other books. The
paper shows that the eigenvalues of the smaller shelf are linear too. So it is enough to look at the three smallest sets
of rules that fail, and for these a small computation by hand shows that some eigenvalue is not linear.

## Check it

    python3 verify.py

This needs Python 3.8 or later and no other packages, and it takes less than a minute. The last line has to be
CONFIRMED. The program knows only the rules of the process. It lists all 405 sets of rules on up to 6 books and computes
the tables of the moves for 363 of them. In 188 cases it compares the eigenvalues with the theorem, in whole numbers
modulo a large prime. In the other 175 cases it shows that the eigenvalues cannot all be linear.

    python3 second_check.py

This also takes less than a minute, shares no code with the first program, and tests the steps of the proof. Both
programs run on GitHub after every change. They cover only small cases. That the statement holds for every number of
books rests on the proof, which does not use them. The file numbers.json has the numbers that the programs compare.

## Earlier work

- For books without rules the eigenvalues were found around 1991 by P. Donnelly, by S. Kapoor and E. M. Reingold, and
  by R. M. Phatarfod. The paper has the references.
- Ayyer, Klee and Schilling introduced the process with rules [1]. They found the eigenvalues when every book has at
  most one direct successor, asked the question, and made the conjecture [2].
- S. Poznanović and K. Stasikelis proved that the eigenvalues are linear for a larger family of rules, showed that a
  part of the conjecture is false, and stated the second conjecture [3]. In [4] they connected the question with a
  class of monoids for which B. Steinberg had found the eigenvalues of random walks.

How the work was made is stated in the Acknowledgments of the paper.

## What stays open

Is there a direct way to see how often an eigenvalue occurs, for example by counting certain orders of the books? For
rules that form separate chains this is known [1].

## References

1. A. Ayyer, S. Klee and A. Schilling, [Combinatorial Markov chains on linear
   extensions](https://arxiv.org/abs/1205.7074), *Journal of Algebraic Combinatorics* 39 (2014), 853-881.
2. A. Ayyer, S. Klee and A. Schilling, [Markov chains for promotion operators](https://arxiv.org/abs/1307.7499), in:
   *Algebraic Monoids, Group Embeddings, and Algebraic Combinatorics*, Fields Institute Communications 71 (2014),
   285-304. Section 7.
3. S. Poznanović and K. Stasikelis, [Properties of the promotion Markov chain on linear
   extensions](https://arxiv.org/abs/1708.03633), *Journal of Algebraic Combinatorics* 47 (2018), 505-528.
4. S. Poznanović and K. Stasikelis, [Random shuffles on trees using extended
   promotion](https://arxiv.org/abs/1908.11764), *International Journal of Algebra and Computation* 29 (2019), 561-580.

The paper has the full list of references.

## License and citation

Programs and data: MIT License. Paper and text: CC BY 4.0. See [LICENSE](LICENSE) and
[LICENSE-TEXT.md](LICENSE-TEXT.md). To cite this work, use [CITATION.cff](CITATION.cff) or the "Cite this
repository" button on GitHub.
