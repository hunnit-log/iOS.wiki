관련 이슈 : [#2](https://github.com/hunnit-log/iOS/issues/2)

## 버저닝 포맷 및 명칭
> [여기](https://wiserloner.tistory.com/466) 를 참고하였습니다.
> major, minor 까지는 어딜가나 동일하게 부르는거같은데, patch, build 는 잘 모르겠네요... 그냥 임의로 명명해보았습니다.

```
0.0.0.0
major.minor.patch.build
```
### major version
- 호환이 안되는 변경, Framework 변경, 함수 삭제, 이름 변경 등의 커다란 변경사항을 말합니다. 구조 자체가 변화

### minor version
- 호환이 가능한 변경, 기능 추가, 컴포넌트 추가, 클래스 추가, 함수 추가 등, 변경사항이 이전의 버전에서 추가되는 것을 뜻합니다.

### patch version
- hot fix, 버그수정, 디자인, 기획 누락등의 수정을 의미합니다. 
- Milestone 과 외부 앱 배포(Appstore) 의 최소 단위가 됩니다.

### build number
- 팀 내부 앱 배포(Testflight 등)를 위한 넘버링입니다.
