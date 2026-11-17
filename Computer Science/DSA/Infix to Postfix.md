This algorithm is implemented using the [[Stack]] data structure.

The order in which the operators are pushed or popped from the stack depends on the **precedence** and **parentheses**.

The incoming expression is expected to be presented in a array of characters (or a string in C) terminated by '\0' (null).

###### Precedence:
Higher precedence operators (like / and \*) must be evaluated before lower precedence operators (like + and -).

If the operator in the stack has a higher or equal precedence than the current operator the operator in the stack is popped and put at the end of the expression and the next operator in the stack is compared using the same rules (to check if it has the same precedence[^1]) and current operator is finally pushed to the stack. [^2]

[^1]: as the only case a double check is required when the first check yields a higher precedence operator in stack followed by a lower precedence operator when the current operator is also lower precedence operator

[^2]: The only notable exception to this case is the ^ (power) operator which is right associative in contrast to + - \* / which are left associative. In this case pop from the stack only when the operator is strictly greater than '^'.

###### Parentheses:
Opening parentheses should always be pushed to the stack.
Closing parentheses should mean popping all the operators from the stack (and adding them to the final expression) until an opening parentheses is found. Then both the parentheses are discarded.