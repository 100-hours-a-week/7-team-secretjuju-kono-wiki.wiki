# 📂 Spring Boot 프로젝트 구조

```plaintext
/
├── build/                        # 빌드 결과물 저장 디렉토리
├── .idea/                        # IntelliJ IDEA 설정 파일
├── .git/                         # Git 버전 관리 디렉토리
├── .gradle/                      # Gradle 캐시 및 설정 파일
├── gradle/                       # Gradle Wrapper 관련 파일
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── org/
│   │   │       └── secretjuju/
│   │   │           └── kono/
│   │   │               └── KonoApplication.java  # 메인 실행 클래스
│   │   └── resources/
│   │       └── application.properties            # Spring Boot 설정 파일
│   └── test/
│       └── java/
│           └── org/
│               └── secretjuju/
│                   └── kono/
│                       └── KonoApplicationTests.java  # 테스트 클래스
├── gradlew                        # Unix용 Gradle Wrapper 실행 파일
├── gradlew.bat                    # Windows용 Gradle Wrapper 실행 파일
├── settings.gradle                 # Gradle 설정 파일
├── .gitattributes                  # Git 속성 파일
├── .gitignore                      # Git 무시 파일 목록
├── build.gradle                    # Gradle 빌드 스크립트
└── README.md                       # 프로젝트 설명서
