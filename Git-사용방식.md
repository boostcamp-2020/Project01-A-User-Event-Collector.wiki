## 브랜치 전략
> fork 하지 않고 ...

```
.  
├── master  
│   └── dev  
|       ├── BE  
|       ├── FE  
|       |   └── FE/feat/login  
|       |             ⇣  
│       └── iOS  
|           └── iOS/feat/login  
|                     ⇣  
```

## commit 컨벤션
> 기타 필요한 정보는 라벨 붙이기!

예시
```
[iOS] feat: 로그인 구현했습니다...
[iOS] hotfix: 버그 수정
```

## PR 컨벤션
> 기타 필요한 정보는 라벨 붙이기!

```
제목: [iOS] 제목입니다.

>한줄 요약

## 구현내용

### 화면(optional)
<img width="331" alt="스크린샷 2020-10-29 오전 12 29 12" src="https://user-images.githubusercontent.com/62557093/97458209-d3cd8500-197d-11eb-9b88-d652052cad1e.png">

### 학습 내용(optional)
어떤 기술써서 어떻게 했다. 에 대한 기술 설명

## 논의사항
추가적으로 주석이나, 코딩 컨벤션 같은 걸 명확히 하지 않아 함수명 짓는데 고민되는 것 같아요
```func setNavigationBar()``` 과 같은 이름의 임의로(?) 사용하였는데 같이 얘기 나눠 보고 싶네요❗️
```