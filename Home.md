# 문제 대처 매뉴얼

## 도메인 확인

Godaddy에서 구매한 도메인을 클라우드플레어 네임서버에서 서비스중이므로

* Godaddy에 계속 비용을 지불하고있는지 확인한다.
* 클라우드플레어 프록시가 동작하는지 확인한다.

## b.purdueka.org문제인 경우

### 서버 확인

Aws lightsail의 bitnami wordpress instance 사용중이므로

* AWS에 계속 비용을 지불하고있는지 확인한다.
* lightsail에서 apache가 계속 돌고있는지 확인한다.
* lightsail 인스턴스 메모리 부족인지 확인한다.

## purdueka.org문제인 경우

### 깃헙 액션 확인

[깃헙 스태틱 페이지](https://github.com/purdueka/purdueka.github.io)를 클라우드 플레어 CNAME alias하여 사용하고 있으므로

* [깃헙 액션이 성공했는지 확인한다.](https://github.com/purdueka/purdueka.github.io/actions/)
