# CSE-3113: Microprocessor and Assembly Language Lab

20 questions with full 8086 code for EMU8086.

## Contents

**A. INPUT / OUTPUT**

- [Q1. Read a character and display it](#q1)
- [Q2. Input port to output port](#q2)
- [Q3. Display a string](#q3)

**B. TWO DIGIT CALCULATION**

- [Q4. Summation](#q4)
- [Q5. Multiplication](#q5)
- [Q6. Subtraction](#q6)
- [Q7. Division](#q7)

**C. LETTER CONVERSION**

- [Q8. Upper case to lower case](#q8)
- [Q9. Lower case to upper case](#q9)

**D. COMPARE**

- [Q10. Smallest of two](#q10)
- [Q11. Biggest of two](#q11)

**E. LOOP (1 TO 10)**

- [Q12. Sum of all numbers](#q12)
- [Q13. Sum of odd numbers](#q13)
- [Q14. Sum of even numbers](#q14)

**F. ARITHMETIC WITH FLAGS**

- [Q15. Add two 16 bit numbers](#q15)
- [Q16. Subtract two 16 bit numbers](#q16)
- [Q17. Multiply two numbers](#q17)
- [Q18. Divide two numbers](#q18)

**G. LOGICAL AND SHIFT**

- [Q19. AND, OR, XOR, NOT](#q19)
- [Q20. Shift operations](#q20)

---

## A. INPUT / OUTPUT

<a id="q1"></a>

### Q1. Read a character from the keyboard and display it on the screen using interrupt 21H.

```asm
data segment
    pkey db "press any key...$"
ends

stack segment
    dw 128 dup(0)
ends

code segment
start:
    mov ax, data
    mov ds, ax
    mov es, ax

    mov ah, 1
    int 21h            ; keyboard to AL
    mov dl, al
    mov ah, 2
    int 21h            ; DL to screen

    mov ax, 4c00h      ; exit
    int 21h
ends
end start
```

<a id="q2"></a>

### Q2. Take input from an input port and send the data to an output port.

```asm
data segment
    pkey db "press any key...$"
ends

stack segment
    dw 128 dup(0)
ends

code segment
start:
    mov ax, data
    mov ds, ax
    mov es, ax

    mov ah, 1
    int 21h            ; keyboard to AL
    mov dl, al
    mov ah, 2
    int 21h            ; DL to monitor

    mov ax, 4c00h      ; exit
    int 21h
ends
end start
```

<a id="q3"></a>

### Q3. Display a string terminated by a $ sign using INT 21H function 09H.

```asm
data segment
    msg db "Hello World$"
ends

stack segment
    dw 128 dup(0)
ends

code segment
start:
    mov ax, data
    mov ds, ax
    mov es, ax

    lea dx, msg        ; address of string
    mov ah, 9
    int 21h            ; print string

    mov ax, 4c00h      ; exit
    int 21h
ends
end start
```

---

## B. TWO DIGIT CALCULATION

<a id="q4"></a>

### Q4. Write a program for summation of two digits.

```asm
data segment
    pkey db "press any key...$"
ends

stack segment
    dw 128 dup(0)
ends

code segment
start:
    mov ax, data
    mov ds, ax
    mov es, ax

    mov ah, 1
    int 21h            ; first input
    sub al, 30h        ; ASCII to number
    mov bl, al
    int 21h            ; second input
    sub al, 30h

    add al, bl         ; sum
    mov ah, 0
    aam                ; split two digits
    add ax, 3030h      ; convert to ASCII
    mov bx, ax

    mov ah, 2
    mov dl, '='
    int 21h
    mov dl, bh
    int 21h            ; print first digit
    mov dl, bl
    int 21h            ; print second digit

    mov ax, 4c00h      ; exit
    int 21h
ends
end start
```

<a id="q5"></a>

### Q5. Write a program for multiplication of two digits.

```asm
data segment
    pkey db "press any key...$"
ends

stack segment
    dw 128 dup(0)
ends

code segment
start:
    mov ax, data
    mov ds, ax
    mov es, ax

    mov ah, 1
    int 21h            ; first input
    sub al, 30h        ; ASCII to number
    mov bl, al
    int 21h            ; second input
    sub al, 30h

    mul bl             ; AX = AL x BL
    aam                ; split two digits
    add ax, 3030h      ; convert to ASCII
    mov bx, ax

    mov ah, 2
    mov dl, '='
    int 21h
    mov dl, bh
    int 21h            ; print first digit
    mov dl, bl
    int 21h            ; print second digit

    mov ax, 4c00h      ; exit
    int 21h
ends
end start
```

<a id="q6"></a>

### Q6. Write a program for subtraction of two digits.

```asm
data segment
    pkey db "press any key...$"
ends

stack segment
    dw 128 dup(0)
ends

code segment
start:
    mov ax, data
    mov ds, ax
    mov es, ax

    mov ah, 1
    int 21h            ; first input
    sub al, 30h        ; ASCII to number
    mov bl, al
    int 21h            ; second input
    sub al, 30h

    sub bl, al         ; first - second
    add bl, 30h        ; convert to ASCII

    mov ah, 2
    mov dl, '='
    int 21h
    mov dl, bl
    int 21h            ; print answer

    mov ax, 4c00h      ; exit
    int 21h
ends
end start
```

<a id="q7"></a>

### Q7. Write a program for division of two digits.

```asm
data segment
    pkey db "press any key...$"
ends

stack segment
    dw 128 dup(0)
ends

code segment
start:
    mov ax, data
    mov ds, ax
    mov es, ax

    mov ah, 1
    int 21h            ; first input
    sub al, 30h        ; ASCII to number
    mov bl, al
    int 21h            ; second input
    sub al, 30h

    mov cl, al         ; divisor
    mov al, bl         ; dividend
    mov ah, 0
    div cl             ; AL quot, AH rem
    add ax, 3030h      ; convert to ASCII
    mov bx, ax

    mov ah, 2
    mov dl, '='
    int 21h
    mov dl, bl
    int 21h            ; print quotient
    mov dl, ' '
    int 21h
    mov dl, bh
    int 21h            ; print remainder

    mov ax, 4c00h      ; exit
    int 21h
ends
end start
```

---

## C. LETTER CONVERSION

<a id="q8"></a>

### Q8. Convert an upper case letter to a lower case letter.

```asm
data segment
    pkey db "press any key...$"
ends

stack segment
    dw 128 dup(0)
ends

code segment
start:
    mov ax, data
    mov ds, ax
    mov es, ax

    mov ah, 1
    int 21h            ; capital letter
    add al, 20h        ; make it small
    mov dl, al
    mov ah, 2
    int 21h            ; print

    mov ax, 4c00h      ; exit
    int 21h
ends
end start
```

<a id="q9"></a>

### Q9. Convert a lower case letter to an upper case letter.

```asm
data segment
    pkey db "press any key...$"
ends

stack segment
    dw 128 dup(0)
ends

code segment
start:
    mov ax, data
    mov ds, ax
    mov es, ax

    mov ah, 1
    int 21h            ; small letter
    sub al, 20h        ; make it capital
    mov dl, al
    mov ah, 2
    int 21h            ; print

    mov ax, 4c00h      ; exit
    int 21h
ends
end start
```

---

## D. COMPARE

<a id="q10"></a>

### Q10. Find the smallest from two numbers/characters.

```asm
data segment
    pkey db "press any key...$"
ends

stack segment
    dw 128 dup(0)
ends

code segment
start:
    mov ax, data
    mov ds, ax
    mov es, ax

    mov ah, 1
    int 21h            ; first input
    mov bl, al
    int 21h            ; second input

    cmp bl, al         ; compare
    jb l1              ; BL is smaller
    mov bl, al

l1: mov ah, 2
    mov dl, '='
    int 21h
    mov dl, bl
    int 21h            ; print answer

    mov ax, 4c00h      ; exit
    int 21h
ends
end start
```

<a id="q11"></a>

### Q11. Find the biggest from two numbers/characters.

```asm
data segment
    pkey db "press any key...$"
ends

stack segment
    dw 128 dup(0)
ends

code segment
start:
    mov ax, data
    mov ds, ax
    mov es, ax

    mov ah, 1
    int 21h            ; first input
    mov bl, al
    int 21h            ; second input

    cmp bl, al         ; compare
    ja l1              ; BL is bigger
    mov bl, al

l1: mov ah, 2
    mov dl, '='
    int 21h
    mov dl, bl
    int 21h            ; print answer

    mov ax, 4c00h      ; exit
    int 21h
ends
end start
```

---

## E. LOOP (1 TO 10)

<a id="q12"></a>

### Q12. Add all numbers from 1 to 10 and display result with status flags.

```asm
data segment
    pkey db "press any key...$"
ends

stack segment
    dw 128 dup(0)
ends

code segment
start:
    mov ax, data
    mov ds, ax
    mov es, ax

    mov al, 0          ; sum
    mov bl, 1          ; first number
    mov cx, 10         ; loop counter
l1: add al, bl
    inc bl             ; next number
    loop l1

    aam                ; split two digits
    add ax, 3030h      ; convert to ASCII
    mov bx, ax
    mov dl, bh
    mov ah, 2
    int 21h            ; print first digit
    mov dl, bl
    int 21h            ; print second digit

    mov ax, 4c00h      ; exit
    int 21h
ends
end start
```

<a id="q13"></a>

### Q13. Add all odd numbers from 1 to 10 and display result with status flags.

```asm
data segment
    pkey db "press any key...$"
ends

stack segment
    dw 128 dup(0)
ends

code segment
start:
    mov ax, data
    mov ds, ax
    mov es, ax

    mov al, 0          ; sum
    mov bl, 1          ; first number
    mov cx, 5          ; loop counter
l1: add al, bl
    add bl, 2          ; next odd number
    loop l1

    aam                ; split two digits
    add ax, 3030h      ; convert to ASCII
    mov bx, ax
    mov dl, bh
    mov ah, 2
    int 21h            ; print first digit
    mov dl, bl
    int 21h            ; print second digit

    mov ax, 4c00h      ; exit
    int 21h
ends
end start
```

<a id="q14"></a>

### Q14. Add all even numbers from 1 to 10 and display result with status flags.

```asm
data segment
    pkey db "press any key...$"
ends

stack segment
    dw 128 dup(0)
ends

code segment
start:
    mov ax, data
    mov ds, ax
    mov es, ax

    mov al, 0          ; sum
    mov bl, 2          ; first number
    mov cx, 5          ; loop counter
l1: add al, bl
    add bl, 2          ; next even number
    loop l1

    aam                ; split two digits
    add ax, 3030h      ; convert to ASCII
    mov bx, ax
    mov dl, bh
    mov ah, 2
    int 21h            ; print first digit
    mov dl, bl
    int 21h            ; print second digit

    mov ax, 4c00h      ; exit
    int 21h
ends
end start
```

---

## F. ARITHMETIC WITH FLAGS

<a id="q15"></a>

### Q15. Add two 16 bit numbers using different addressing mode and show result with status flags.

```asm
data segment
    n1 dw 1234h
    n2 dw 1111h
ends

stack segment
    dw 128 dup(0)
ends

code segment
start:
    mov ax, data
    mov ds, ax
    mov es, ax

    mov ax, 1234h
    add ax, 1111h      ; immediate

    mov ax, 1234h
    mov bx, 1111h
    add ax, bx         ; register

    mov ax, n1
    add ax, n2         ; direct

    mov ax, n1
    lea si, n2
    add ax, [si]       ; register indirect

    mov ax, 4c00h      ; exit
    int 21h
ends
end start
```

<a id="q16"></a>

### Q16. Subtract two 16 bit numbers using different addressing mode and show result with status flags.

```asm
data segment
    n1 dw 1234h
    n2 dw 1111h
ends

stack segment
    dw 128 dup(0)
ends

code segment
start:
    mov ax, data
    mov ds, ax
    mov es, ax

    mov ax, 1234h
    sub ax, 1111h      ; immediate

    mov ax, 1234h
    mov bx, 1111h
    sub ax, bx         ; register

    mov ax, n1
    sub ax, n2         ; direct

    mov ax, n1
    lea si, n2
    sub ax, [si]       ; register indirect

    mov ax, 4c00h      ; exit
    int 21h
ends
end start
```

<a id="q17"></a>

### Q17. Multiply two numbers and show result with status flags.

```asm
data segment
    pkey db "press any key...$"
ends

stack segment
    dw 128 dup(0)
ends

code segment
start:
    mov ax, data
    mov ds, ax
    mov es, ax

    mov al, 25h
    mov bl, 17h
    mul bl             ; AX = AL x BL

    mov ax, 4c00h      ; exit
    int 21h
ends
end start
```

<a id="q18"></a>

### Q18. Perform division of two numbers and show result with status flags.

```asm
data segment
    pkey db "press any key...$"
ends

stack segment
    dw 128 dup(0)
ends

code segment
start:
    mov ax, data
    mov ds, ax
    mov es, ax

    mov ax, 25h        ; AH = 0, AL = 25h
    mov bl, 17h
    div bl             ; AL quot, AH rem

    mov ax, 4c00h      ; exit
    int 21h
ends
end start
```

---

## G. LOGICAL AND SHIFT

<a id="q19"></a>

### Q19. Perform AND/OR/NOT/X-OR operation of two numbers and display result with status flags. (Use different addressing mode)

```asm
data segment
    n1 db 25h
    n2 db 17h
ends

stack segment
    dw 128 dup(0)
ends

code segment
start:
    mov ax, data
    mov ds, ax
    mov es, ax

    mov al, 25h
    and al, 17h        ; immediate

    mov al, 25h
    mov bl, 17h
    or al, bl          ; register

    mov al, n1
    xor al, n2         ; direct

    lea si, n1
    mov al, [si]       ; register indirect
    not al

    mov ax, 4c00h      ; exit
    int 21h
ends
end start
```

<a id="q20"></a>

### Q20. Perform different shift operation and show the result with status flags.

```asm
data segment
    pkey db "press any key...$"
ends

stack segment
    dw 128 dup(0)
ends

code segment
start:
    mov ax, data
    mov ds, ax
    mov es, ax

    mov al, 25h
    shl al, 1          ; shift left

    mov al, 25h
    shr al, 1          ; shift right

    mov al, 85h
    sar al, 1          ; keep sign

    mov ax, 4c00h      ; exit
    int 21h
ends
end start
```
