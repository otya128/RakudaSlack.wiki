# IF
```
IF expression THEN statement newline
```
ELSEや複数行は未実装

# FOR
```
FOR VAR=expression TO expression[STEP expression]
 statements
```

NEXTでカウンタをSTEP分(無指定の時1)進める

# PRINT
```
PRINT (expression;,)*
? (expression;,)*
```
バッファに出力する

# 

# Function
## CALL
```
CALL command$
CALL command$,message$
CALL command$,message$,argument$
```

command$については[[Command]]参照  