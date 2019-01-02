# spring project start
1. Group id : 전체적인 프로젝트 아이디 (EX) 지하철, spring4)   
2. artifact id : 세부적인 아이디, (ex) 2호선, 3호선.., testpjt)  

3. spring은 모듈로 이루어져 있다. (artifact)
4. spring의 버전은 그룹아이디로 해당(spring ver2, ver1.2,, 이런거)

5. pom.xml 작성 --> 필요한 모듈을 가져오기 위한 것.

## JDK, JRE
- 개발자는 JDK가 있어야 개발을 할 수 있고, 단지 프로그램만을 사용하는 사용자라면 JRE만 설치되어 있으면 된다.

## java vs javac
- 환경변수에 셋팅하는 이유 : javac.exe, java.exe를 다른 디렉토리에서도 실행할 수 있도록 하기 위해 환경 변수(Path)에 bin 경로를 등록 한다. 
- JavaProject폴터/src/main/java ==> 앞으로 만들어지는 자바 파일들이 관리되는 폴더
- JavaProject폴터/src/main/resource ==> 자원을 관리하는 폴더, 스프링 설정 파일(xml) 또는 프로퍼티 파일 등이 관리된다. 
- java, resource 폴더는 스프링 프레임워크의 기본 구조를 이루는 폴더로, 개발자는 이대로 폴더를 구성해야 한다. 

- resources 폴더 
- MAVEN이 build를 할때, java와 resouce의 구조를 맞춰야 제대로 빌드가 된다. 

- 원격지 어딘가의 라이브러리에서 다운로드해서
pom.xml에 명시한 곳에 , 라이브러리(모듈1, 2)에 라이브러리로 명시만 하면
원격지의 라이브러리가 슝슝 다운로드 되서 내 프로젝에서 삽입해서 사용될 수 있도록 한다. 
