C 언어는 구조적이고 절차적인 프로그래밍 언어로, 다양한 시스템 프로그래밍과 응용 프로그램을 작성하는 데 사용됩니다. C 언어의 주요 문법을 간단히 정리해보겠습니다.

### 1. **주석 (Comments)**
주석은 프로그램에 설명을 추가할 때 사용됩니다. C에서 주석은 `/* */` 또는 `//`로 작성할 수 있습니다.

- 한 줄 주석: `// 주석 내용`
- 여러 줄 주석: `/* 주석 내용 */`

### 2. **변수 선언 (Variable Declaration)**
C에서 변수를 사용하려면 먼저 선언해야 합니다. 변수 선언 시 데이터 타입을 지정합니다.

```c
int a;    // 정수형 변수
float b;  // 실수형 변수
char c;   // 문자형 변수
```

### 3. **데이터 타입 (Data Types)**
C에서 자주 사용하는 데이터 타입은 다음과 같습니다:
- `int` : 정수형
- `float` : 단정도 실수형
- `double` : 배정도 실수형
- `char` : 문자형

### 4. **입력과 출력 (Input/Output)**
입력은 `scanf`, 출력은 `printf`를 사용합니다.

```c
#include <stdio.h>

int main() {
    int num;
    printf("Enter a number: ");
    scanf("%d", &num);  // 사용자 입력 받기
    printf("You entered: %d\n", num);  // 출력
    return 0;
}
```

### 5. **연산자 (Operators)**
C에서 사용하는 주요 연산자는 다음과 같습니다:
- **산술 연산자**: `+`, `-`, `*`, `/`, `%`
- **비교 연산자**: `==`, `!=`, `<`, `>`, `<=`, `>=`
- **논리 연산자**: `&&`, `||`, `!`
- **대입 연산자**: `=`, `+=`, `-=`, `*=`, `/=`
  
### 6. **제어문 (Control Statements)**
- **조건문 (if, else)**:
```c
if (condition) {
    // 조건이 참일 때 실행될 코드
} else {
    // 조건이 거짓일 때 실행될 코드
}
```
- **반복문 (for, while, do-while)**:
```c
for (int i = 0; i < 10; i++) {
    // 반복할 코드
}

while (condition) {
    // 반복할 코드
}
```
- **switch 문**:
```c
switch (expression) {
    case value1:
        // value1일 때 실행될 코드
        break;
    case value2:
        // value2일 때 실행될 코드
        break;
    default:
        // 기본 실행될 코드
}
```

### 7. **함수 (Functions)**
C에서는 함수를 사용하여 코드를 구조화할 수 있습니다. 함수는 반환 타입, 함수 이름, 매개변수 등을 정의할 수 있습니다.

```c
#include <stdio.h>

int add(int x, int y) {
    return x + y;
}

int main() {
    int result = add(3, 5);
    printf("Result: %d\n", result);
    return 0;
}
```

### 8. **배열 (Arrays)**
배열은 같은 타입의 여러 값을 저장할 수 있는 변수입니다.

```c
int arr[5]; // 크기가 5인 정수형 배열
arr[0] = 10; // 배열의 첫 번째 요소에 값 할당
```

### 9. **포인터 (Pointers)**
포인터는 변수의 메모리 주소를 저장하는 변수입니다.

```c
int a = 10;
int *ptr = &a;  // a의 주소를 ptr에 저장
printf("%d\n", *ptr);  // 포인터가 가리키는 값 출력
```

### 10. **구조체 (Structures)**
구조체는 서로 다른 데이터 타입들을 하나로 묶는 데 사용됩니다.

```c
struct Person {
    char name[50];
    int age;
};

struct Person person1;
strcpy(person1.name, "Alice");
person1.age = 30;
```

### 11. **헤더 파일 (Header Files)**
C에서 표준 라이브러리 함수나 사용자 정의 함수들을 포함하려면 `#include` 지시어를 사용하여 헤더 파일을 포함해야 합니다.

```c
#include <stdio.h>  // 표준 입력/출력 함수 포함
#include <stdlib.h> // 표준 라이브러리 함수 포함
```

### 12. **메모리 관리 (Memory Management)**
동적 메모리 할당은 `malloc`, `calloc`, `realloc` 등을 사용하여 할 수 있습니다.

```c
int *ptr = (int*)malloc(sizeof(int) * 10);  // 10개의 정수를 위한 메모리 할당
free(ptr);  // 메모리 해제
```

### 13. **파일 입출력 (File I/O)**
파일을 다루기 위해서는 `fopen`, `fclose`, `fread`, `fwrite` 등의 함수를 사용합니다.

```c
#include <stdio.h>

int main() {
    FILE *fp = fopen("test.txt", "w");  // 파일 열기
    fprintf(fp, "Hello, File!");  // 파일에 쓰기
    fclose(fp);  // 파일 닫기
    return 0;
}
```

---

이상으로 C 언어의 기본 문법을 간략히 정리했습니다. C 언어는 매우 강력한 언어지만, 메모리 관리와 포인터를 잘 이해하고 사용해야 제대로 활용할 수 있습니다. C를 잘 배우면 다른 프로그래밍 언어로의 이해도 더 깊어지게 됩니다.