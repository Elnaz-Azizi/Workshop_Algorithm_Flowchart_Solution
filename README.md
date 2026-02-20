# Algorithm and Flowchart Workshop

For each question in this workshop, you must complete **two** things:

1.  **Write the pseudocode**
2.  **Draw the flowchart** using either
    - **Option 1:** Draw.io (recommended) → export image → upload to
      your repository → link it in this file
    - **Option 2 (optional):** Write a Mermaid flowchart directly in
      Markdown
    - **Option 3 (optional):** Any other valid method

👉 **IMPORTANT:** At the **bottom of each question**, add the
following sections:

### ✔ Pseudocode

### ✔ Flowchart

---

## 1. Check Even or Odd Number

Design an algorithm and flowchart that take a number as input and
determine whether it is even or odd.

### ✔ Pseudocode

```text
START
    INPUT number
    IF number % 2 == 0 THEN
        PRINT Even
    ELSE
        PRINT Odd
    ENDIF
END
```

### ✔ Flowchart

```mermaid
flowchart TD
    A([Start]) --> I[/Get input N/]
    I --> B{N % 2 == 0 ?}
    B -->|Yes| C[/Print Even/]
    B -->|No| D[/Print Odd/]
    C --> E([End])
    D --> E([End])
```

---

## 2. Calculate Total and Average Marks

### ✔ Pseudocode

```text
START
    INPUT mark1
    INPUT mark2
    INPUT mark3
    total = mark1 + mark2 + mark3
    average = total / 3
    PRINT Total
    PRINT Average
END
```

### ✔ Flowchart

```mermaid
flowchart TD
    A([Start]) --> I[/Input mark1, mark2, mark3/]
    I --> B[total = mark1 + mark2 + mark3]
    B --> C[average = total / 3]
    C --> D[/Print Total/]
    D --> E[/Print Average/]
    E --> F([End])
```

---

## 3. Display Multiplication Table

### ✔ Pseudocode

```text
START
    INPUT number
    i = 1
    WHILE i <= 10 DO
        product = number * i
        PRINT number, " x ", i, " = ", product
        i = i + 1
    ENDWHILE
END
```

### ✔ Flowchart

```mermaid
flowchart TD
    A([Start]) --> I[/Input number/]
    I --> B[i = 1]
    B --> C{ i <= 10? }
    C -->|Yes| D[product = number * i]
    D --> E[/Print multiplication line/]
    E --> F[i = i + 1]
    F --> C
    C -->|No| G([End])
```

---

## 4. Positive, Negative, or Zero Check

### ✔ Pseudocode

```text
START
    INPUT number
    IF number > 0 THEN
        PRINT Positive
    ELSE IF number < 0 THEN
        PRINT Negative
    ELSE
        PRINT Zero
    ENDIF
END
```

### ✔ Flowchart

```mermaid
flowchart TD
    A([Start]) --> I[/Input number/]
    I --> B{number > 0?}
    B -->|Yes| C[/Print Positive/]
    B -->|No| D{number < 0?}
    D -->|Yes| E[/Print Negative/]
    D -->|No| F[/Print Zero/]
    C --> G([End])
    E --> G([End])
    F --> G([End])
```

---

## 5. Simple Interest Calculator

### ✔ Pseudocode

```text
START
    INPUT P
    INPUT R
    INPUT T
    SI = (P * R * T) / 100
    PRINT SI
END
```

### ✔ Flowchart

```mermaid
flowchart TD
    A([Start]) --> I[/Input P, R, T/]
    I --> B["SI = (P * R * T) / 100"]
    B --> C[/Print SI/]
    C --> D([End])
```

---

## 6. Average Temperature Calculation

### ✔ Pseudocode

```text
START
    sum = 0
    day = 1
    WHILE day <= 7 DO
        INPUT temp
        sum = sum + temp
        day = day + 1
    ENDWHILE
    average = sum / 7
    PRINT average
END
```

### ✔ Flowchart

```mermaid
flowchart TD
    A([Start]) --> B[sum = 0]
    B --> C[day = 1]
    C --> D{day <= 7?}
    D -->|Yes| E[/Input temp/]
    E --> F[sum = sum + temp]
    F --> G[day = day + 1]
    G --> D
    D -->|No| H[average = sum / 7]
    H --> I[/Print average/]
    I --> J([End])
```

---

## 7. Calculate Area of a Rectangle

### ✔ Pseudocode

```text
START
    INPUT length
    INPUT width
    area = length * width
    PRINT area
END
```

### ✔ Flowchart

```mermaid
flowchart TD
    A([Start]) --> I[/Input length/]
    I --> J[/Input width/]
    J --> B[area = length * width]
    B --> C[/Print area/]
    C --> D([End])
```

---

## 8. Determine Pass or Fail

### ✔ Pseudocode

```text
START
    INPUT average
    IF average >= 50 THEN
        PRINT Pass
    ELSE
        PRINT Fail
    ENDIF
END
```

### ✔ Flowchart

```mermaid
flowchart TD
    A([Start]) --> I[/Input average/]
    I --> B{average >= 50?}
    B -->|Yes| C[/Print Pass/]
    B -->|No| D[/Print Fail/]
    C --> E([End])
    D --> E([End])
```

---

## 9. Calculate Factorial of a Number

### ✔ Pseudocode

```text
START
    INPUT n
    fact = 1
    i = 1
    WHILE i <= n DO
        fact = fact * i
        i = i + 1
    ENDWHILE
    PRINT fact
END
```

### ✔ Flowchart

```mermaid
flowchart TD
    A([Start]) --> I[/Input n/]
    I --> B[fact = 1]
    B --> C[i = 1]
    C --> D{i <= n?}
    D -->|Yes| E[fact = fact * i]
    E --> F[i = i + 1]
    F --> D
    D -->|No| G[/Print fact/]
    G --> H([End])
```

---

## 10. Calculate Discount on Purchase

### ✔ Pseudocode

```text
START
    INPUT amount
    IF amount > 1000 THEN
        discount = amount * 0.10
    ELSE
        discount = 0
    ENDIF
    finalAmount = amount - discount
    PRINT discount
    PRINT finalAmount
END
```

### ✔ Flowchart

```mermaid
flowchart TD
    A([Start]) --> I[/Input amount/]
    I --> B{amount > 1000?}
    B -->|Yes| C[discount = amount * 0.10]
    B -->|No| D[discount = 0]
    C --> E[finalAmount = amount - discount]
    D --> E[finalAmount = amount - discount]
    E --> F[/Print discount/]
    F --> G[/Print finalAmount/]
    G --> H([End])
```
