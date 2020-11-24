### TypeScript로 Sequelize CLI 사용하기

JavaScript 버전 Sequelize CLI를 사용하다가 이것도 typescript로 사용해야 하지 않겠니..? 라는 말이 팀에서 나왔다...
그 결과 이때까지 한 모든 것을 버리고 다시 시작하기로 결심...! 과감하게 모든 파일을 oldDB라는 폴더에 넣어두고 새로 시작하기로 한다...

![image](https://user-images.githubusercontent.com/52521363/100060294-b3ef8b00-2e6f-11eb-83db-49d6ed60ae55.png)

이렇게 sequelize도 전부 typescript로 새로 깔아주고...

![image](https://user-images.githubusercontent.com/52521363/100060595-19437c00-2e70-11eb-9d3f-9205293bd9fa.png)

공식 문서에서 필요하다고 하는 녀석들을 다운받고... tsconfig 설정도 바꿔준다.

![image](https://user-images.githubusercontent.com/52521363/100060741-527bec00-2e70-11eb-9527-ec48a96a226b.png)

이젠 진짜로 시작합니다...!

![image](https://user-images.githubusercontent.com/52521363/100062254-a7b8fd00-2e72-11eb-9e2e-75bd7dfeb576.png)

...?왜 실행이 안되는거죠? 너무나 당황해버린 것...
그 이유는 migrations-path 때문이였다... 공식 문서에 확인해보면 
```
It's usually the case that the compiled JavaScript code will be put in a different directory than the source TypeScript code, so whereas sequelize-cli had one migrations-path setting, sequelize-cli-typescript has two: migrations-source-path and migrations-compiled-path, which default to /migrations and /migrations/compiled respectively.
```

그랬다...  migrations-source-path, migrations-compiled-path로 바꿔야 되는 것이다.

![image](https://user-images.githubusercontent.com/52521363/100062877-a936f500-2e73-11eb-9c64-48f8677563a8.png)

요럤던 .sequelierc 파일을 아래와 같이 변경했다.

![image](https://user-images.githubusercontent.com/52521363/100063297-5c9fe980-2e74-11eb-9e3e-a8707d7450b7.png)

이제 폴더들이 생성됬으니 전에 했던 녀석들을 옮길 차례...

![image](https://user-images.githubusercontent.com/52521363/100063791-0da68400-2e75-11eb-874a-38a2d71fc314.png)

모델을 생성해보려고 하는데 되지 않는다. 이게 무슨 일..? 한번 마이그레이션을 해보아야 하나?

![image](https://user-images.githubusercontent.com/52521363/100063942-3a5a9b80-2e75-11eb-879c-182bf67ae3e7.png)
s

해보니 그래도 문제가 있다... 이녀석 시작부터 심상치가 않군.. 원인인 config.js로 가보자...? 넌 왜 js니...

![image](https://user-images.githubusercontent.com/52521363/100064056-60803b80-2e75-11eb-9252-ca4c7d720d3c.png)

module.exports를 앞에 붙여줘서 해결한다...

![image](https://user-images.githubusercontent.com/52521363/100064397-d389b200-2e75-11eb-982d-b6decaf752d3.png)

이후 migrations_compiled 폴더를 만들어주니 해결... 그렇다면 원래 문제인 모델 생성으로 돌아가볼까?

![image](https://user-images.githubusercontent.com/52521363/100064496-f0be8080-2e75-11eb-9652-091efd7a14af.png)

ok 해결이 잘 된것을 확인할 수 있었다. 그렇다면 이전 모델을 전부 작성하자~!

CLI로 생성된 녀석들을 살펴보니...
![image](https://user-images.githubusercontent.com/52521363/100064789-4dba3680-2e76-11eb-9d35-530024ae06aa.png)

![image](https://user-images.githubusercontent.com/52521363/100064809-5448ae00-2e76-11eb-9967-5f6579e743e9.png)

기본적으로 만들어지는 녀석에 에러는 없어야되는거 아니냐..ㅋㅋㅋ....
뒤의 녀석은 export가 하나라서 export default를 사용해서 에러를 없앴는데 앞의 녀석은 어떻게 해야할지 감이 오지 않았다.
그렇다면 방법은..? 구글링...

앞의 녀석을 구글링 하기 전에 뒤의 녀석의 SequelizeStatic을 import하는 것을 고치려고 했으나...? 어찌된 일인지 정말 관련된 정보를 찾을수가 없다...

구글링을 2시간동안 해본 결과 버전이 잘못되었다는 것을 알 수 있다. sequelize-typescript-cli는 공식이 아니였던 것!
아무리 검색해도 나오지 않고 내가 내린 결론이지만 그것이 정답인지는 확신할 수 없지만... 그것이 맞는 것 같다.
결국 새로 짜기로 했다... 파이팅...
