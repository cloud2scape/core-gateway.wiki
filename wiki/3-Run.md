# 실행
## 1. 환경 설정
### JDK 설치
자바 개발 키트(JDK)를 설치합니다. 
[Oracle JDK](https://www.oracle.com/kr/java/technologies/downloads/) 또는 [OpenJDK](https://openjdk.java.net/install/)를 사용할 수 있습니다.

### IDE 설치
IntelliJ IDEA, Eclipse, VS Code 등 자바 개발을 위한 IDE를 설치합니다.

## 2. 프로젝트 클론
프로젝트를 클론합니다.
```bash
git clone git@github.com:cloud2scape/core-gateway.git
```

## 3. 의존성 설치
프로젝트 루트 디렉토리로 이동하여 의존성을 설치합니다.
```bash
./gradlew clean build -x test
```

## 4. 환경변수 설정
필요한 경우 .env 파일을 사용하여 환경 변수를 설정합니다. 
환경 변수 값에 대한 설명은 [여기](https://github.com/cloud2scape/core-gateway/custom-properties)를 참조하세요.

## 5. 실행
프로젝트 루트 디렉토리로 이동하여 서버를 실행합니다.
```bash
./gradlew bootRun
```

또는, jar 파일을 직접 실행할 수도 있습니다.
```bash
java -jar target/core-gateway.jar
```

## 6. 애플리케이션 접근
브라우저를 열고 http://localhost:8080 으로 접속하여 애플리케이션이 정상적으로 실행되었는지 확인합니다.