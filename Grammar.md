Version 0.1.0 of JOGO implements the underneath grammar (described in EBNF-notation).

    PROGRAM             := STATEMENTS
    STATEMENTS          := STATEMENT
                         | STATEMENT STATEMENTS
    STATEMENT           := BUILT-IN <VARARGS>
                         | SPECIAL-FORM
                         | FUNCTION-CALL <VARARGS>
                         | ASSIGNMENT
    BUILT-IN            := forward EXPRESSION
                         | fd EXPRESSION
                         | back EXPRESSION
                         | bk EXPRESSION
                         | left EXPRESSION
                         | lt EXPRESSION
                         | right EXPRESSION
                         | rt EXPRESSION
                         | home
                         | penup
                         | pu
                         | pendown
                         | pd
                         | clean
                         | cg
                         | setc EXPRESSION
                         | setpc EXPRESSION
                         | setpencolor EXPRESSION
                         | hideturtle
                         | ht
                         | showturtle
                         | st
    SPECIAL-FORM        := FUNCTION-DEFINITION
                         | CONTROL-STRUCTURE
    FUNCTION-DEFINITION := to ARG-DEF STATEMENTS end
    ARG-DEF             := :ARG-NAME
                         | :ARG-NAME ARG-DEF
    CONTROL-STRUCTURE   := repeat EXPRESSION [ STATEMENTS ]
                         | if EXPRESSION [ STATEMENTS ]
                         | ifelse EXPRESSION [ STATEMENTS.true ] [ STATEMENTS.false ]
    FUNCTION-CALL       := FUNCTION-NAME <VARARGS>
    FUNCTION-NAME       := LITERAL
    EXPRESSION          := OR-CLAUSE
    OR-CLAUSE           := AND-CLAUSE
                         | AND-CLAUSE or OR-CLAUSE
    AND-CLAUSE          := EQUALITY-EXPRESSION
                         | EQUALITY-EXPRESSION and AND-CLAUSE
    EQUALITY-EXPRESSION := EQUALITY-OPERAND
                         | EQUALITY-OPERAND == EQUALITY-OPERAND
    EQUALITY-OPERAND    := ADDITIVE-EXPRESSION
                         | ADDITIVE-EXPRESSION < ADDITIVE-EXPRESSION
                         | ADDITIVE-EXPRESSION > ADDITIVE-EXPRESSION
    ADDITIVE-EXPRESSION := MULTIPLICATIVE-EXPRESSION
                         | MULTIPLICATIVE-EXPRESSION + ADDITIVE-EXPRESSION
                         | MULTIPLICATIVE-EXPRESSION - ADDITIVE-EXPRESSION
    MULTIPLICATIVE-EXPR := UNARY-EXPRESSIONMULTIPLICATIVE-EXPRESSION
                         | UNARY-EXPRESSION / MULTIPLICATIVE-EXPRESSION
                         | UNARY-EXPRESSION ^ MULTIPLICATIVE-EXPRESSION
                         | UNARY-EXPRESSION
    UNARY-EXPRESSION    := SIMPLE-EXPRESSION
                         | - SIMPLE-EXPRESSION
    SIMPLE-EXPRESSION   := NUMBER
                         | VARIABLE
                         | BOOLEAN
                         | ( EXPRESSION )
    NUMBER              := [0-9]+
    VARIABLE            := LITERAL
    LITERAL             := [A-Za-z][A-Za-z0-9]*
    BOOLEAN             := true
                         | false
    ASSIGNMENT          := VARIABLE = EXPRESSION