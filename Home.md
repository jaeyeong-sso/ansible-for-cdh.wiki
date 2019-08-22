- Cloudera Manager Server 에서 제공하는 기능범주 외의 작업, <br>
  즉, 각 host 의 OS 설정(Disk mount 상태를 고려한 서비스별 file system 경로("/var/lib/..", "/var/log/.." 에 대한 symbolic-link 작업, hosts 파일 배포 등)을 수행하는 방식을 Ansible 기반(Role-base)으로 처리.

- Ansible Playbook 작성시 중점 고려사항 : 
  - 반복실행시에도 동작의 멱등성을 보장하기 위하여, "command" 나 "shell" action 사용을 지양하고, 선언형 방식(e.g. "state:present" or "state:absent") 위주로 작성.
  - 세부 동작시나리오에 따라, entry task yml 작성 (e.i. 2개 Role * 3개 Action(e.g. install/post-install/uninstall)별 = 총 6개) 수가 많아지므로, 관리의 효율화가 떨어짐 <= 을 극복하고자 "tags" 개념을 활용하여, Action 에 맵핑함(수행시 entry task yml 및 tags 지정).
