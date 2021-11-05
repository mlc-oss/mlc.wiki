Airflow 관련 정보 정리 


[타 회사 사례]
라인 엔지니어링
https://engineering.linecorp.com/ko/blog/data-engineering-with-airflow-k8s-1/
- K8S 기반 운영 사례고 DAG 생성 관련해서도 설명되어있음, 멀티테넌트 개념은 별도로 생각해야함

카카오 2019 dev
- 정석적인 airflow 사례, 매일 쌓이는 고객 데이터를 수집하는 분석하는 부분을 스케줄러로 자동화
https://mk.kakaocdn.net/dn/if-kakao/conf2019/%EB%B0%9C%ED%91%9C%EC%9E%90%EB%A3%8C_2019/T03-S04.pdf

AWS MWAA 
- 매니지드 에어플로우인만큼 에어플로우 자체에 많은 부분을 생각해서 개발한 것이 보임.
- docs 기능 읽어보면 플랫폼으로서 제공할때 어떤점을 고려할지 알게됨
https://docs.aws.amazon.com/mwaa/latest/userguide/amazon-mwaa-user-guide.pdf



[에어플로우 기본]

오퍼레이터 
https://airflow.apache.org/docs/apache-airflow/stable/_api/airflow/operators/index.html
- ansible에서 플레이북 메서드가 있듯이, airflow에서도 작업을 메서드로 정의하고 airflow가 관리하도록 할수있음 
- CSP와 Hadoop , k8s 오퍼레이터가 본 프로젝트 주 활용사항이 될듯

테스트용 사이트
- 이거저것 다 해볼것 
- IP 유출 대비해서 별도 URL로 공유

