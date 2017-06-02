# SPO Machine program examples

Hello world:
    
    LDR 'H'
    OUT
    LDR 'e'
    OUT
    LDR 'l'
    OUT
    OUT
    LDR 'o'
    OUT
    LDR ' '
    OUT
    LDR 'W'
    OUT
    LDR 'o'
    OUT
    LDR 'r'
    OUT
    LDR 'l'
    OUT
    LDR 'd'
    OUT
    LDR '!'
    OUT

Вывод (ASCII):

`Hello World!`

Числа Фибоначчи:

    start:	LDR 0
    	STR [0]
    	INC
    	STR [1]
    	IN
    	IFN
    	JMP end
    	STR [2]
    next: 	DEC
    	STR [2]
    	IFZ
    	JMP out
    	LDR [0]
    	STR [3]
    	LDR [1]
    	STR [0]
    	ADD [3]
    	STR [1]
    	LDR [2]
    	JMP next
    out:	LDR [1]
    	OUT
    	JMP start
    end:	HLT

Ввод (числа):

`3 1 4 5 6 7 8 9 10 11 12 13`

Вывод (числа):

`2 1 3 5 8 13 21 34 55 89 144 233`