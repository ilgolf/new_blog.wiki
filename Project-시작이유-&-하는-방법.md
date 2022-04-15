## 프로젝트 시작이유

프로젝트를 하면서 블로그를 개발하며 비즈니스 적인 문제를 고민하고 도메인에 대한 이해를 하며 진행하는 프로젝트 입니다. 그런 만큼 단순 구현이 아닌 고민이 들어간
코드를 작성해야 합니다. 그리고 성능을 꼭 생각하며 프로젝트에 임해주시길 바랍니다.

## 기술 스택 

Spring boot 2.6.6 + gradle/maven + Java 11 + Spring data JPA + JWT + Spring Security + H2 Database

## 프로젝트 하는 법

1. 해당 Repository를 fork 한다. 

<img width="380" alt="fork" src="https://user-images.githubusercontent.com/77387861/163569373-b3c9c60e-f23f-4ee4-a661-1f101e967954.PNG">

2. git clone 을 하여 본인 로컬 저장소에 저장한다.

<img width="439" alt="캡처" src="https://user-images.githubusercontent.com/77387861/163568751-acf7fd84-8e6d-4046-b697-79d056e01fe2.PNG">


명령어 - git clone `복사한 링크`


3. README파일에 존재하는 ERD를 보며 Entity를 설계하여 작성한다. 

4. 그리고 application.yml은 각자 /src/main/resources 에 추가해주길 바랍니다. 

<img width="211" alt="application yml" src="https://user-images.githubusercontent.com/77387861/163568984-948085d0-c455-4138-a4cd-da4d105bb7b6.PNG">

5. `Git flow` 방식을 이용하여 `Pull Request`를 올려주면 리뷰 후 develop 브런치에 머지하면 됩니다.