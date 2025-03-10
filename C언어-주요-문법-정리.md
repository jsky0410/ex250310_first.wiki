C언어의 주요 문법을 간단히 정리하면 다음과 같습니다:

1. 변수 선언과 자료형
C언어는 변수를 사용하기 전에 반드시 선언해야 합니다.
자료형(데이터 타입)은 변수에 저장될 값의 종류를 정의합니다.
기본 자료형: int, char, float, double, long, short 등.
c
복사
int x = 10;
char c = 'A';
float f = 3.14;
double d = 5.6789;
2. 입출력
printf()는 출력 함수, scanf()는 입력 함수입니다.
c
복사
int x;
printf("Enter a number: ");
scanf("%d", &x);  // 사용자로부터 정수 입력받기
printf("You entered: %d\n", x);  // 출력
3. 연산자
C언어는 다양한 연산자를 지원합니다:
산술 연산자: +, -, *, /, %
비교 연산자: ==, !=, >, <, >=, <=
논리 연산자: && (AND), || (OR), ! (NOT)
대입 연산자: =, +=, -=, *=, /=, %= 등
c
복사
int a = 5, b = 3;
int sum = a + b;  // 덧셈
if (a > b) {
    printf("a는 b보다 큽니다.\n");
}
4. 조건문
if, else if, else 구문을 사용하여 조건에 따라 분기할 수 있습니다.
c
복사
if (x > 0) {
    printf("양수입니다.\n");
} else if (x == 0) {
    printf("0입니다.\n");
} else {
    printf("음수입니다.\n");
}
5. 반복문
C언어에서는 for, while, do-while 반복문을 사용하여 반복 작업을 처리합니다.
c
복사
// for문 예시
for (int i = 0; i < 5; i++) {
    printf("%d ", i);  // 0 1 2 3 4
}

// while문 예시
int i = 0;
while (i < 5) {
    printf("%d ", i);
    i++;
}

// do-while문 예시
int j = 0;
do {
    printf("%d ", j);
    j++;
} while (j < 5);
6. 함수
C언어는 함수를 사용하여 코드를 모듈화합니다. 함수는 반환형 함수명(매개변수) 형식으로 정의됩니다.
c
복사
// 함수 선언 및 정의
int add(int a, int b) {
    return a + b;
}

// 함수 호출
int result = add(3, 4);  // result에 7이 저장됨
7. 배열
배열은 같은 자료형의 여러 값을 하나의 변수에 저장하는 데 사용됩니다.
c
복사
int arr[5] = {1, 2, 3, 4, 5};  // 크기 5인 배열
printf("%d\n", arr[2]);  // 3 출력
8. 포인터
포인터는 메모리 주소를 저장하는 변수로, C언어에서 중요한 개념입니다.
&는 변수의 주소를 얻는 연산자이고, *는 포인터가 가리키는 값을 참조하는 연산자입니다.
c
복사
int x = 10;
int *ptr = &x;  // x의 주소를 ptr에 저장
printf("%d\n", *ptr);  // ptr이 가리키는 값 출력, 10
9. 구조체 (struct)
구조체는 여러 데이터 타입을 하나로 묶어 하나의 사용자 정의 자료형을 만드는 방법입니다.
c
복사
struct Person {
    char name[50];
    int age;
};

struct Person p1 = {"John", 30};
printf("%s, %d\n", p1.name, p1.age);  // John, 30
10. 주석
C언어에서는 //로 한 줄 주석을, /* ... */로 여러 줄 주석을 작성할 수 있습니다.
c
복사
// 이것은 한 줄 주석입니다.
/* 이것은
   여러 줄
   주석입니다. */
11. 헤더 파일과 라이브러리
#include 지시어를 사용하여 외부 라이브러리나 헤더 파일을 포함시킬 수 있습니다.
c
복사
#include <stdio.h>  // 표준 입출력 함수 사용을 위한 헤더 파일
#include <stdlib.h>  // 동적 메모리 할당 등을 위한 헤더 파일
이 외에도 동적 메모리 관리, 파일 입출력, 예외 처리 등 다양한 기능을 C언어는 지원하지만, 기본적인 문법은 위와 같습니다. C언어를 배우면서 이들을 차근차근 익혀나가면 좋습니다!