# Arithmetic-operation-using-8086
# 8086 Assembly Language Programs for Arithmetic Operations

## AIM

To write and execute Assembly Language Programs to perform arithmetic operations for the 8086 microprocessor.

---

## APPARATUS REQUIRED

* Personal Computer with MASM Software

---

## 1. ADDITION

#### Algorithm

1. Initialize memory location in HL register.
2. Store 1st data.
3. Increment HL to enter 2nd data.
4. Move 2nd number to accumulator.
5. Decrement HL.
6. Add value in memory with accumulator.
7. Store result.
8. Stop.


## FLOW CHART
<img width="707" height="1024" alt="image" src="https://github.com/user-attachments/assets/b5a7062d-e294-47cd-9683-a40de25e82de" />


#### Program

```asm
CODE SEGMENT
ASSUME CS:CODE, DS:CODE
ORG 1000H
MOV CL,00H
MOV AX,1234H
MOV BX,1234H
ADD AX,BX
JNC L1
INC CL
L1:MOV SI,1200H
MOV [SI],AX
MOV [SI+2],CL
MOV AH,4CH
INT 21H
CODE ENDS
END
```

#### Output Table

<img width="808" height="1521" alt="1d30dae0-edcf-453a-be03-dc6071c768fa" src="https://github.com/user-attachments/assets/57a02734-849d-4c15-a120-81ac4e7d8a88" />
#### Manual Calculations
<img width="853" height="1459" alt="effbea6e-fae3-407f-962b-ec6d07357883" src="https://github.com/user-attachments/assets/0ac251d4-30a1-45fa-aa51-32a566aabe63" />
## OUTPUT IMAGE FROM MASM SOFTWARE
<img width="852" height="530" alt="eb950c60-76fe-48a4-ba01-5d4fdddfe9f4" src="https://github.com/user-attachments/assets/73f90484-b14c-4019-9786-6d3556f677da" />

## 2. SUBTRACTION
<img width="837" height="1494" alt="9cbc97ad-a788-420e-b0c3-6620b2d98069" src="https://github.com/user-attachments/assets/407aebf5-37ad-41b5-9b20-d61ceef02b89" />

1. Initialize memory and store 1st data.
2. Increment to get 2nd data.
3. Move 2nd data to accumulator.
4. Subtract memory content.
5. Store result.

## FLOWCHART

<img width="578" height="797" alt="image" src="https://github.com/user-attachments/assets/564c3c7a-33ce-4a1c-8920-beb5c24b9b47" />


#### Program
```asm
CODE SEGMENT
ASSUME CS: CODE, DS: CODE
ORG 1000H
MOV SI,2000H
MOV CL,00H
MOV AX,[SI]
MOV BX,[SI+02H]
SUB AX,BX
JNC L1
INC CL
L1:
MOV [SI+04H],AX
MOV [SI+06H],CL
MOV AH,4CH
INT 21H
CODE ENDS
END
```


#### Output Table

<img width="837" height="1494" alt="image" src="https://github.com/user-attachments/assets/04a5d6da-0ffc-4221-885f-b90324080514" />

#### Manual Calculations

<img width="832" height="1492" alt="image" src="https://github.com/user-attachments/assets/83870042-99eb-4808-9c96-66fed1a2bcd0" />



## OUTPUT SCREEN FROM MASM SOFTWARE
<img width="877" height="417" alt="image" src="https://github.com/user-attachments/assets/545814f0-911a-4221-b2c6-a2f91bea460a" />

## 3. MULTIPLICATION

#### Algorithm

1. Initialize memory and store operands.
2. Move operands to registers.
3. Multiply.
4. Store result.

##FLOWCHART

<img width="569" height="906" alt="image" src="https://github.com/user-attachments/assets/88be88ff-2896-4a88-b73d-84ccffd2fcf9" />



#### Program

```asm
CODE SEGMENT
ASSUME CS: CODE, DS: CODE
ORG 1000H
MOV SI,2000H
MOV DX,0000H
MOV AX,[SI]
MOV BX,[SI+02H]
MUL BX
MOV [SI+04H],AX
MOV [SI+06H],DX
MOV AH,4CH
INT 21H
CODE ENDS
END
```

#### Output Table

<img width="853" height="1500" alt="image" src="https://github.com/user-attachments/assets/4acabba2-784c-4cac-83cc-4dd715ec5b4b" />


#### Manual Calculations
<img width="832" height="1492" alt="image" src="https://github.com/user-attachments/assets/a0ea980e-7825-4bd1-9682-0adf8335d936" />

## OUTPUT SCREEN FROM MASM SOFTWARE
<img width="871" height="536" alt="image" src="https://github.com/user-attachments/assets/f7f6c77c-205d-4c3d-bcb5-933c9109e097" />

## 4. DIVISION

#### Algorithm

1. Load memory location of operands.
2. Perform division.
3. Store result.

   ## FLOWCHART
<img width="1065" height="802" alt="image" src="https://github.com/user-attachments/assets/25b4a483-0d42-494b-8639-1af3ea17191b" />


#### Program

```asm
CODE SEGMENT
ASSUME CS: CODE, DS: CODE
ORG 1000H
MOV SI,2000H
MOV DX,0000H
MOV AX,[SI]
MOV BX,[SI+02H]
DIV BX
MOV [SI+04H],AX
MOV [SI+06H],DX
MOV AH,4CH
INT 21H
CODE ENDS
END
```

#### Output Table

<img width="858" height="1496" alt="image" src="https://github.com/user-attachments/assets/5c4370d1-308d-4d69-b620-0a7d5f88b723" />


#### Manual Calculations

<img width="832" height="1492" alt="image" src="https://github.com/user-attachments/assets/a0ea980e-7825-4bd1-9682-0adf8335d936" />

## OUTPUT FROM MASM SOFTWARE

<img width="867" height="521" alt="image" src="https://github.com/user-attachments/assets/1987d80a-c494-4874-9235-2bab0a97e679" />


## RESULT

Thus, the Assembly Language Programs for 8086 to perform arithmetic operations (Addition, Subtraction, Multiplication, and Division) using both direct and indirect methods were successfully written and executed using MASM.

