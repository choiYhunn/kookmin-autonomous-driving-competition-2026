# Mission Supervisor 재구성

[English](README.md) · 2026 국민대학교 자율주행 경진대회 예선

SKKU EMP 팀의 ROS 2 / Unity 예선 작업에서 확인한 mission supervision을 hardware-independent Python 모듈로 새로 구성했습니다. 원본 제출 코드는 포함하지 않습니다.

![연속 frame 확인을 통한 mission transition 및 emergency override 예시](docs/portfolio-overview.svg)

- WAIT_GREEN: 연속 green confirmation 이후 CONE 상태 전환.
- CONE/LANE: 경로 관측 유효성에 따라 조향 및 속도 선택. Lane loss와 invalid path는 저속 직진 fallback, school zone은 speed cap.
- FINISHED: 정지 유지.
- Emergency override: 모든 mission에 우선해 정지, 연속 clear 확인 후 해제.

```bash
python -m unittest discover -s tests -v
```

[Supervisor](src/mission_supervisor.py) · [Tests](tests/test_mission_supervisor.py) · [출처 및 기여](docs/provenance.md)

팀 역할 자료에는 ROS 2 환경, framework, sensor integration 및 debugging 작업이 남아 있으나 원본 파일별 저작자를 확인할 수 없습니다. 개인 공개 산출물은 새로 작성한 mission decision logic 및 테스트입니다. 실제 perception, ROS communication, calibration, 실차·Unity 성능은 검증 범위 밖입니다.
