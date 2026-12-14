# MinGW 설치 및 사용 매뉴얼

Oct 21, 2026 · @Kyungho Hong

## 1. MinGW란 무엇인가

MinGW는 리눅스의 대표 컴파일러인 GCC(gcc, g++)를 Windows에서 쓸 수 있게 해 주는 도구 모음입니다. 설치하면 명령 프롬프트에서 C/C++ 코드를 컴파일해 Windows용 실행 파일(.exe)을 만들 수 있습니다. 이 매뉴얼은 현재 가장 권장되는 **MSYS2를 통한 MinGW-w64 설치** 방법을 기준으로 합니다.

### MinGW와 MinGW-w64의 차이

| 구분 | MinGW (원조) | MinGW-w64 |
| --- | --- | --- |
| 상태 | 2013년 무렵 개발 중단, 사실상 사용 종료 | 현재도 활발히 업데이트 |
| 지원 | 32비트만 | 64비트와 32비트 |
| GCC 버전 | 매우 오래됨 | 최신 GCC(14 이상) |
| 권장 여부 | 사용하지 마세요 | 이 매뉴얼에서 사용 |

인터넷의 오래된 강좌에 나오는 `mingw-get-setup.exe`(SourceForge)는 원조 MinGW 설치 프로그램입니다. 최신 C++ 기능이 동작하지 않을 수 있으니 피하세요.

### 설치 방법(배포판) 비교

| 방법 | 장점 | 단점 | 추천 대상 |
| --- | --- | --- | --- |
| MSYS2 (권장) | 공식 문서가 안내하는 방식, 명령 한 줄로 설치·업데이트 | 처음에 터미널 사용이 낯설 수 있음 | 대부분의 학생 |
| WinLibs | 압축만 풀면 끝, 설치 과정 없음 | 업데이트를 직접 다시 받아야 함 | 관리자 권한이 없는 PC, USB에 넣어 다닐 때 |

### Visual Studio와 무엇이 다른가요?

Visual Studio는 Microsoft 컴파일러(MSVC)와 편집기, 디버거를 모두 담은 통합 개발 환경입니다. MinGW는 **컴파일러만** 제공하므로 코드는 메모장, VS Code 같은 편집기로 쓰고 명령어로 컴파일합니다. 리눅스 GCC와 같은 명령어를 쓰기 때문에, 학교 실습 서버나 코딩 테스트 환경(대부분 GCC)과 결과가 비슷하다는 장점이 있습니다.

## 2. 설치하기 (MSYS2)

MSYS2를 설치한 뒤, 그 안의 패키지 관리자 `pacman`으로 GCC를 내려받는 2단계 방식입니다. 전체 과정은 10\~20분 정도 걸리며, 64비트 Windows 10 이상이 필요합니다.

### 1단계: MSYS2 설치

1. [msys2.org](https://www.msys2.org/)에 접속해 설치 파일(`msys2-x86_64-날짜.exe`)을 내려받습니다.
2. 설치 파일을 실행하고 **Next**를 누릅니다.
3. 설치 폴더는 기본값 `C:\msys64`를 그대로 둡니다. 경로에 한글이나 공백이 들어가면 오류가 날 수 있습니다.
4. 설치가 끝나면 "Run MSYS2 now"에 체크된 상태로 **Finish**를 누릅니다.

명령어에 익숙하다면 PowerShell에서 `winget install MSYS2.MSYS2` 한 줄로 설치할 수도 있습니다.

### 2단계: MSYS2 업데이트

Windows 시작 메뉴에서 **MSYS2 UCRT64**를 실행합니다(보라색이 아닌 **노란색 계열 아이콘**). 열린 터미널에 다음을 입력합니다.

```bash
pacman -Syu
```

`Proceed with installation? [Y/n]`이 나오면 **Y**와 Enter를 누릅니다. 업데이트 도중 터미널이 자동으로 닫히면, 다시 **MSYS2 UCRT64**를 열고 같은 명령을 한 번 더 실행합니다. "there is nothing to do"가 나오면 완료입니다.

### 3단계: GCC 컴파일러 설치

같은 터미널에서 다음을 입력합니다. gcc, g++, gdb(디버거), make가 한 번에 설치됩니다.

```bash
pacman -S --needed base-devel mingw-w64-ucrt-x86_64-toolchain
```

- `Enter a selection (default=all):`이 나오면 그냥 **Enter**(전체 선택)를 누릅니다.
- `Proceed with installation? [Y/n]`에 **Y**를 누르면 내려받기가 시작됩니다.

gcc만 최소로 설치하려면 `pacman -S mingw-w64-ucrt-x86_64-gcc`를 사용합니다. 다만 디버거(gdb)가 빠지므로 위의 toolchain 설치를 권장합니다.

### MSYS2 터미널 종류 구분

시작 메뉴에 MSYS2 관련 항목이 여러 개 보이는데, 학생은 **UCRT64**만 쓰면 됩니다.

| 터미널 | 용도 | 패키지 이름 접두어 |
| --- | --- | --- |
| UCRT64 (권장) | 최신 Windows 런타임 기반 64비트 개발 | `mingw-w64-ucrt-x86_64-` |
| MINGW64 | 예전 방식(MSVCRT) 64비트 개발 | `mingw-w64-x86_64-` |
| CLANG64 | GCC 대신 Clang 컴파일러 사용 | `mingw-w64-clang-x86_64-` |
| MSYS | MSYS2 자체 관리용, 프로그램 개발에는 쓰지 않음 | 접두어 없음 |

인터넷 강좌가 `mingw-w64-x86_64-gcc`처럼 MINGW64 패키지를 안내해도 동작은 하지만, 설치한 터미널과 PATH 경로를 그에 맞춰 일치시켜야 합니다. 한 가지 방식만 골라 일관되게 쓰세요.

### 대안: WinLibs (설치 없이 사용)

관리자 권한이 없거나 설치가 어려운 경우, [winlibs.com](https://winlibs.com/)에서 최신 **UCRT, x86\_64(64비트)** 버전 zip 파일을 받아 `C:\mingw64`처럼 짧은 경로에 압축을 풉니다. 그 뒤 3장의 PATH 설정에서 `C:\mingw64\bin`을 추가하면 됩니다.

## 3. 환경 변수 PATH 설정과 설치 확인

PATH에 컴파일러 폴더 `C:\msys64\ucrt64\bin`을 추가해야 명령 프롬프트, PowerShell, VS Code 어디서든 `gcc`를 쓸 수 있습니다. MSYS2 UCRT64 터미널 안에서만 쓸 거라면 이 단계는 건너뛰어도 됩니다.

### PATH 추가하기

1. Windows 검색창에 **환경 변수**를 입력하고 **시스템 환경 변수 편집**을 엽니다.
2. 아래쪽 **환경 변수** 버튼을 누릅니다.
3. 위쪽 **사용자 변수** 목록에서 **Path**를 선택하고 **편집**을 누릅니다.
4. **새로 만들기**를 누르고 `C:\msys64\ucrt64\bin`을 입력합니다(WinLibs 사용 시 `C:\mingw64\bin`).
5. **확인**을 세 번 눌러 모든 창을 닫습니다.
6. 이미 열려 있던 명령 프롬프트, VS Code는 **모두 닫고 다시 열어야** 변경 사항이 적용됩니다.

### 설치 확인

새 명령 프롬프트(Win+R → `cmd`)를 열고 다음을 입력합니다.

```bat
gcc --version
g++ --version
gdb --version
where gcc
```

`gcc.exe (Rev..., Built by MSYS2 project) 14.x.x`처럼 버전이 나오고, `where gcc` 결과가 `C:\msys64\ucrt64\bin\gcc.exe`이면 성공입니다.

`'gcc'은(는) 내부 또는 외부 명령... 이 아닙니다`가 나오면 PATH 경로에 오타가 없는지, 창을 새로 열었는지 확인하세요. `where gcc`에 경로가 여러 개 나오면 맨 위의 것이 사용되니, 예전에 설치한 다른 MinGW 경로는 PATH에서 지우거나 아래로 내리세요.

## 4. 기본 사용법: 컴파일하고 실행하기

C는 `gcc`, C++는 `g++`로 컴파일하고, `-o` 뒤에 만들 실행 파일 이름을 적습니다. 순서는 항상 **코드 작성 → 컴파일 → 실행**입니다.

### C 프로그램

1. 작업 폴더를 만듭니다(예: `C:\dev\hello`).
2. 메모장이나 VS Code로 아래 코드를 `hello.c`로 저장합니다.

```c
#include <stdio.h>

int main(void) {
    printf("Hello, MinGW!\n");
    return 0;
}
```

3. 명령 프롬프트에서 해당 폴더로 이동한 뒤 컴파일하고 실행합니다.

```bat
cd C:\dev\hello
gcc hello.c -o hello.exe
hello.exe
```

### C++ 프로그램

```cpp
#include <iostream>

int main() {
    std::cout << "Hello, MinGW!" << std::endl;
    return 0;
}
```

```bat
g++ hello.cpp -o hello.exe
hello.exe
```

### 터미널별 실행 방법 차이

| 사용하는 터미널 | 실행 명령 | 경로 구분자 |
| --- | --- | --- |
| 명령 프롬프트(cmd) | `hello.exe` 또는 `hello` | `\` (예: `cd C:\dev`) |
| PowerShell | `.\hello.exe` | `\` |
| MSYS2 UCRT64 | `./hello.exe` | `/` (예: `cd /c/dev`) |

### 컴파일 결과 읽기

- **아무 메시지 없이 끝나면 성공**입니다. 폴더에 `hello.exe`가 생깁니다.
- `error:`는 반드시 고쳐야 하는 오류이며, 실행 파일이 만들어지지 않습니다.
- `warning:`은 경고로, 실행 파일은 만들어지지만 버그의 신호인 경우가 많습니다.
- 메시지 형식은 `파일이름:줄:열: error: 설명`입니다. 예를 들어 `hello.c:4:5: error: expected ';'`는 4번째 줄 5번째 칸 근처에 세미콜론이 빠졌다는 뜻입니다.

## 5. 자주 쓰는 gcc/g++ 옵션

과제용으로는 아래 한 줄을 기본으로 쓰면 좋습니다. 경고를 최대한 보여 주고, 디버깅 정보를 넣고, 최신 C++ 표준을 사용합니다.

```bat
g++ -std=c++20 -Wall -Wextra -g main.cpp -o main.exe
```

C 언어라면 `gcc -std=c17 -Wall -Wextra -g main.c -o main.exe`를 사용합니다.

| 옵션 | 의미 | 예시 |
| --- | --- | --- |
| `-o 이름` | 출력 파일 이름 지정. 생략하면 `a.exe` | `gcc a.c -o a.exe` |
| `-Wall` | 주요 경고 모두 표시 (항상 권장) | `gcc -Wall a.c` |
| `-Wextra` | 추가 경고 표시 | `gcc -Wall -Wextra a.c` |
| `-Werror` | 경고를 오류로 처리 | `gcc -Wall -Werror a.c` |
| `-g` | 디버깅 정보 포함(GDB 사용 시 필수) | `g++ -g a.cpp` |
| `-O0` / `-O2` | 최적화 끔 / 일반 최적화 | `g++ -O2 a.cpp` |
| `-std=c++17`, `-std=c++20` | C++ 표준 버전 선택 | `g++ -std=c++20 a.cpp` |
| `-std=c11`, `-std=c17` | C 표준 버전 선택 | `gcc -std=c17 a.c` |
| `-c` | 링크하지 않고 오브젝트 파일(.o)만 생성 | `gcc -c a.c` |
| `-I 폴더` | 헤더 파일(.h)을 찾을 폴더 추가 | `gcc -I include a.c` |
| `-L 폴더` | 라이브러리를 찾을 폴더 추가 | `gcc a.c -L lib -lfoo` |
| `-l이름` | 라이브러리 링크 (`-lm`은 수학 라이브러리) | `gcc a.c -lm` |
| `-static` | 필요한 DLL을 실행 파일에 포함 | `g++ -static a.cpp -o a.exe` |
| `-E` | 전처리 결과만 출력 | `gcc -E a.c` |
| `-S` | 어셈블리 코드(.s) 생성 | `gcc -S a.c` |
| `-fexec-charset=CP949` | 문자열을 CP949로 바꿔 한글 출력 깨짐 방지 | `gcc -fexec-charset=CP949 a.c` |
| `--version` | 컴파일러 버전 확인 | `gcc --version` |

`-static`은 만든 .exe를 MinGW가 없는 다른 PC에서 실행할 때 유용합니다. 옵션 없이 만든 C++ 프로그램은 `libstdc++-6.dll` 같은 DLL이 없어서 다른 PC에서 실행되지 않을 수 있습니다.

## 6. 여러 파일 프로젝트와 make

소스 파일이 여러 개면 모두 함께 컴파일하면 됩니다. 파일이 많아지면 `make`로 명령을 자동화합니다.

### 예시 구조

```text
calc/
├── main.c      (main 함수)
├── calc.c      (함수 구현)
├── calc.h      (함수 선언)
└── Makefile
```

### 방법 1: 한 번에 컴파일

```bat
gcc main.c calc.c -o calc.exe
```

헤더 파일(.h)은 명령에 적지 않습니다. `#include "calc.h"`로 자동으로 포함됩니다.

### 방법 2: 나눠서 컴파일 후 링크

```bat
gcc -c main.c -o main.o
gcc -c calc.c -o calc.o
gcc main.o calc.o -o calc.exe
```

파일 하나만 고쳤을 때 그 파일만 다시 컴파일하면 되므로 큰 프로젝트에서 시간이 절약됩니다.

### 방법 3: make 사용

`Makefile`이라는 이름(확장자 없음)으로 아래 내용을 저장합니다. 명령 앞의 들여쓰기는 **반드시 Tab 문자**여야 합니다(공백 불가).

```makefile
CC = gcc
CFLAGS = -Wall -Wextra -g

calc.exe: main.o calc.o
	$(CC) $(CFLAGS) main.o calc.o -o calc.exe

main.o: main.c calc.h
	$(CC) $(CFLAGS) -c main.c

calc.o: calc.c calc.h
	$(CC) $(CFLAGS) -c calc.c

clean:
	del /Q *.o calc.exe
```

| 터미널 | 빌드 명령 | 정리 명령 |
| --- | --- | --- |
| 명령 프롬프트·PowerShell | `mingw32-make` | `mingw32-make clean` |
| MSYS2 UCRT64 | `make` 또는 `mingw32-make` | `make clean` (`del` 대신 `rm -f *.o calc.exe`로 수정) |

MinGW에서는 make 실행 파일 이름이 `mingw32-make.exe`입니다. 64비트에서도 이름은 같으니 그대로 쓰면 됩니다.

## 7. GDB로 디버깅하기

GDB는 프로그램을 원하는 줄에서 멈추고 변수 값을 확인하는 명령어 기반 디버거입니다. 반드시 `-g` 옵션으로 컴파일한 실행 파일에 사용해야 소스 줄 번호와 변수 이름이 보입니다.

### 기본 흐름

```bat
gcc -g -O0 main.c -o main.exe
gdb main.exe
```

```text
(gdb) break main        ← main 함수 시작에서 멈추도록 설정
(gdb) run               ← 실행
(gdb) next              ← 한 줄 실행
(gdb) print sum         ← 변수 sum 값 확인
(gdb) continue          ← 다음 중단점까지 계속
(gdb) quit              ← 종료
```

### GDB 명령어 표

| 명령 | 줄임 | 기능 |
| --- | --- | --- |
| `run` | `r` | 프로그램 실행 (인자 전달: `run 10 20`) |
| `break 위치` | `b` | 중단점 설정. 위치는 함수 이름 또는 줄 번호 (`b 15`, `b calc.c:20`) |
| `info breakpoints` | `i b` | 중단점 목록 보기 |
| `delete 번호` | `d` | 중단점 삭제 (번호 없으면 전체) |
| `next` | `n` | 한 줄 실행, 함수 호출은 건너뜀 |
| `step` | `s` | 한 줄 실행, 함수 안으로 들어감 |
| `finish` | `fin` | 현재 함수 끝까지 실행하고 나옴 |
| `continue` | `c` | 다음 중단점까지 계속 실행 |
| `until 줄` | `u` | 지정한 줄까지 실행 (반복문 빠져나올 때 유용) |
| `print 식` | `p` | 변수나 식 값 출력 (`p arr[3]`, `p *ptr`, `p i*2`) |
| `display 식` | `disp` | 멈출 때마다 값을 자동 출력 |
| `info locals` | `i lo` | 현재 함수의 지역 변수 전체 보기 |
| `set var 변수=값` |  | 변수 값을 직접 바꾸기 |
| `list` | `l` | 현재 위치 주변 소스 코드 보기 |
| `backtrace` | `bt` | 함수 호출 경로 보기 (오류 위치 추적) |
| `watch 변수` |  | 변수 값이 바뀔 때마다 멈춤 |
| `break 줄 if 조건` |  | 조건부 중단점 (`b 12 if i == 50`) |
| `quit` | `q` | GDB 종료 |

프로그램이 오류로 멈추면(Segmentation fault) 바로 `bt`를 입력하세요. 어느 함수, 몇 번째 줄에서 문제가 생겼는지 알려 줍니다. 명령어 방식이 불편하다면 8장의 VS Code 연동을 사용하면 마우스로 같은 작업을 할 수 있습니다.

## 8. VS Code와 연동하기

VS Code에 Microsoft의 **C/C++ 확장**을 설치하면, MinGW의 gcc와 gdb를 이용해 버튼 하나로 빌드·실행·디버깅할 수 있습니다. 3장의 PATH 설정이 먼저 끝나 있어야 합니다.

### 설정 순서

1. [code.visualstudio.com](https://code.visualstudio.com/)에서 VS Code를 설치합니다.
2. 왼쪽 **확장**(Ctrl+Shift+X)에서 `C/C++`를 검색해 Microsoft가 만든 확장(또는 **C/C++ Extension Pack**)을 설치합니다.
3. **파일 > 폴더 열기**로 작업 폴더(예: `C:\dev\hello`)를 엽니다. 파일만 열지 말고 꼭 폴더를 여세요.
4. `hello.c` 또는 `hello.cpp`를 연 상태에서 오른쪽 위 **▷ 버튼 옆 화살표 > C/C++ 파일 실행**(또는 디버그)을 누릅니다.
5. 컴파일러 선택 목록이 나오면 C는 **gcc.exe**, C++는 **g++.exe** 중 경로가 `C:\msys64\ucrt64\bin`인 항목을 고릅니다.
6. 폴더 안에 `.vscode/tasks.json`이 자동으로 생기고, 아래 **터미널**에 실행 결과가 나옵니다.

### 중단점 디버깅

줄 번호 왼쪽을 클릭해 빨간 점(중단점)을 찍고 **F5**를 누르면 그 줄에서 멈춥니다. Visual Studio와 비슷하게 F10(한 줄 실행), F11(함수 안으로), Shift+F5(중지)를 쓰고, 왼쪽 **변수** 창에서 값을 확인합니다.

### 컴파일 옵션 바꾸기

`.vscode/tasks.json`의 `"args"` 목록에 원하는 옵션을 추가합니다. 예를 들어 C++20과 경고를 켜려면 `"-g"` 다음 줄에 `"-std=c++20"`, `"-Wall"`, `"-Wextra"`를 넣습니다.

```json
"args": [
    "-fdiagnostics-color=always",
    "-g",
    "-std=c++20",
    "-Wall",
    "-Wextra",
    "${file}",
    "-o",
    "${fileDirname}\\${fileBasenameNoExtension}.exe"
]
```

### 입력(scanf, cin)이 필요한 프로그램

출력 창에서는 키보드 입력이 되지 않을 수 있습니다. 입력이 필요하면 **터미널** 창에서 직접 `.\hello.exe`로 실행하거나, 디버깅 설정(`launch.json`)에서 `"externalConsole": true`로 바꿔 별도 콘솔 창에서 실행하세요.

## 9. 자주 겪는 문제와 해결법 (FAQ)

**Q1. `'gcc'은(는) 내부 또는 외부 명령, 실행할 수 있는 프로그램, 또는 배치 파일이 아닙니다.`**

PATH가 설정되지 않았거나 창을 새로 열지 않은 경우입니다. 3장의 경로 `C:\msys64\ucrt64\bin`을 다시 확인하고, 명령 프롬프트와 VS Code를 완전히 닫았다가 여세요. 그래도 안 되면 그 폴더에 `gcc.exe`가 실제로 있는지 탐색기로 확인합니다. 없다면 2장 3단계 설치가 끝나지 않은 것입니다.

**Q2. 한글이 `?`나 깨진 글자로 출력됩니다.**

GCC는 기본적으로 UTF-8로 문자열을 저장하지만, 한국어 Windows 콘솔은 CP949를 씁니다. 다음 중 하나를 선택하세요.

- 컴파일 시 `-fexec-charset=CP949` 옵션 추가
- 실행 전에 콘솔에서 `chcp 65001` 입력(콘솔을 UTF-8로 전환)
- 소스 파일을 UTF-8로 저장했는지 확인(VS Code 오른쪽 아래 인코딩 표시)

**Q3. `undefined reference to 'WinMain'` 오류가 납니다.**

`main` 함수를 찾지 못했다는 뜻입니다. 파일을 저장하지 않고 컴파일했거나, `main` 철자가 틀렸거나, main이 없는 파일만 컴파일한 경우입니다.

**Q4. `undefined reference to '함수이름'` 오류가 납니다.**

함수 선언은 있지만 구현이 담긴 파일을 함께 컴파일하지 않은 경우입니다. `gcc main.c calc.c -o calc.exe`처럼 모든 .c 파일을 함께 넣으세요. 수학 함수(`sqrt`, `pow`)라면 끝에 `-lm`을 붙입니다.

**Q5. 같은 코드인데 Visual Studio에서는 되고 MinGW에서는 안 됩니다.**

`scanf_s`, `#include <conio.h>`의 일부 함수, `#pragma` 같은 Microsoft 전용 기능은 GCC에서 동작하지 않거나 다르게 동작합니다. 표준 함수(`scanf`, `printf`)로 바꾸세요. 반대로 `#include <bits/stdc++.h>`는 GCC에서만 동작합니다.

**Q6. 만든 .exe를 다른 PC에서 실행하면 `libstdc++-6.dll이 없습니다` 오류가 납니다.**

`-static` 옵션을 붙여 다시 컴파일하세요. 필요한 라이브러리가 실행 파일 안에 포함됩니다.

**Q7. 백신 프로그램이 컴파일한 .exe를 바이러스로 차단합니다.**

새로 만든 실행 파일을 일부 백신이 오진하는 경우가 있습니다. 작업 폴더(예: `C:\dev`)를 백신의 검사 예외 폴더로 등록하세요.

**Q8. `pacman` 설치 중 `failed to synchronize`, `could not lock database` 오류가 납니다.**

네트워크 문제거나 이전 설치가 비정상 종료된 경우입니다. MSYS2 창을 모두 닫고 `C:\msys64\var\lib\pacman\db.lck` 파일이 있으면 삭제한 뒤 `pacman -Syu`부터 다시 실행합니다.

**Q9. 컴파일러를 최신 버전으로 업데이트하려면?**

MSYS2 UCRT64 터미널에서 `pacman -Syu`를 실행하면 GCC를 포함한 모든 패키지가 업데이트됩니다. 학기 중에는 과제 마감 직전 업데이트를 피하세요.

## 10. 참고 자료

- [MSYS2 공식 사이트](https://www.msys2.org/) — 설치 파일과 설치 안내, GCC 설치 명령
- [MinGW-w64 공식 시작 안내(MSYS2)](https://www.mingw-w64.org/getting-started/msys2/) — UCRT64 터미널에서 GCC 설치 후 hello 예제 빌드
- [CoolProp MSYS2 설정 문서](https://coolprop.org/coolprop/wrappers/MSYS2/index.html) — UCRT64 toolchain 설치와 원조 MinGW 지원 종료 설명
- [Scivision: Install MSYS2 on Windows](https://www.scivision.dev/install-msys2-windows) — winget 설치와 패키지 접두어 정리
- [WinLibs](https://winlibs.com/) — 설치 없이 쓰는 MinGW-w64 GCC 배포판
- [VS Code: Using GCC with MinGW](https://code.visualstudio.com/docs/cpp/config-mingw) — VS Code 연동 공식 튜토리얼
- [GCC 공식 옵션 문서](https://gcc.gnu.org/onlinedocs/gcc/Option-Summary.html) — 모든 컴파일 옵션 목록
