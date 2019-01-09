# * git 세팅 및 commit 방법  

## 1. git bash 사용 

#### 1-1) git 다운로드 및 설치(반드시 bash 같이 설치)  
- default로 체크되어 있으니 체크해제 하지 말 것
https://git-scm.com/downloads
#### 1-4) git 계정 정보 세팅  
~~~
$git config --global user.name "계정명"
$git config --global user.email "가입시 사용한 메일주소"

(예시) - 팀원 분들 세팅 완료되시면 해당 계정 정보 삭제하겠습니다.
$git config --global user.name "hrkim28"
$git config --global user.email "khr76693@lgcns.com" 
~~~
***
## 2. (예시) visual studio code 사용  (사용하시는 어떠한 툴도 가능합니다.)

#### 2-1) visual studio code 다운로드 https://code.visualstudio.com/download
#### 2-2) java 환경설정

- jdk 설치 https://www.oracle.com/technetwork/java/javase/downloads/index.html
- Visual Studio Code 확장 팩 설치
  - 보기 > 확장 또는 Ctrl + Shift + X
- java 환경변수 설정 VS Code settings.json 에서 수정
  - 파일 > 기본 설정 > 설정 > 확장 > Java Configuration **'settins.json에서 편집'** 클릭
 ```
 {
    "java.home": "C:/Program Files/Java/jdk1.8.0_191"
 }
 ```


