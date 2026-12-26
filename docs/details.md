# How rdparser works inside

[Back to the README](../README.md)

## Step by step

The application processes an input string through a pipeline of components to validate and evaluate it.

1.  **Tokenizer (`TokenMgr.java`)**
    The `TokenMgr` class acts as the lexical analyzer. It scans the raw input string character by character and converts it into a sequence of tokens. Each token represents a category like a number (`n`), an operator (`+`, `-`, `*`, `/`, `^`), or a parenthesis. It includes special logic to distinguish a binary subtraction operator from a unary minus, representing the latter with a unique character (`—`) to simplify parsing.

2.  **Parser (`Parser.java`)**
    The `Parser` implements a predictive recursive descent parser. It uses a stack and the stream of tokens from `TokenMgr` to determine if the expression is syntactically valid according to the grammar rules. If the sequence of tokens can be successfully derived from the grammar, the expression is considered valid.

3.  **Infix to Postfix Conversion (`Infix.java`)**
    Once an expression is validated, the `Infix` class converts it from standard infix notation to postfix notation (Reverse Polish Notation or RPN). This conversion is achieved using a variant of the Shunting-yard algorithm, which processes tokens and manages an operator stack to handle precedence and associativity correctly.

4.  **Postfix Evaluation (`Postfix.java`)**
    The `Postfix` class takes the RPN expression and evaluates it using a stack-based algorithm. It iterates through the postfix tokens, pushing numbers onto a stack. When an operator is encountered, it pops the required number of operands, performs the calculation, and pushes the result back onto the stack. The final result is the last value remaining on the stack.

## The grammar

The parser validates the input expression against the following context-free grammar productions:

1.  `E -> I T`
2.  `I -> + T | - T | ε`
3.  `T -> P F`
4.  `P -> * F | / F | ε`
5.  `F -> B A`
6.  `B -> ^ A | ε`
7.  `A -> ( E ) | N`
8.  `N -> n` (where `n` is any valid real number)

Each non-terminal represents:
*   `E`: Expression
*   `I`: Operation (addition or subtraction)
*   `T`: Term
*   `P`: Product (multiplication or division)
*   `F`: Factor
*   `B`: Base (exponentiation)
*   `A`: Atom
*   `N`: Number
