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

# GOTO
```
GOTO @LABEL
```
行番号ではない

# GOSUB
```
GOSUB @LABEL
```
同上
# RETURN
```
RETURN
RETURN expression
```
関数においては式をとる

# LET
```
LET left=expression
```
leftにexpressionを代入
LETは省略可能

# END
```
END
```
プログラムを終了、関数/クラスにおいては終了という意味がある

# DEF
```
DEF name(args...)
 statements
END
```
argsをとるnameの関数を定義

# CLASS
```
CLASS name
 DEF func(args...)
  statements
 END
 DIM variable
END
```
クラスを定義

# Operator
## MAKEPROCINSTANCE
単項演算子で文字列を与えるとそのラベル/関数を呼ぶコマンドを作成する

## NEW
クラスをインスタンス化する

# Function
## CALL
```
CALL command$
CALL command$,message$
CALL command$,message$,argument$
```

command$については[[Command]]参照  