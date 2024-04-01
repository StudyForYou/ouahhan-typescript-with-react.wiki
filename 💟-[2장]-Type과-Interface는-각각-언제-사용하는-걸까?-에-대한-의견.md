```ts
const metaData: MetadataProps = {
	author: "연우",
	createdAt: 2024-03-27,
	chapter: 2,
	description: "Type과 Interface는 각각 언제 사용하는 걸까?"
	}
	
const { chapter, description } = metaData;
```

아시다시피 객체 타입을 선언할 때는 type, interface 키워드 둘 다 사용이 가능합니다!
두 방식에는 여러 차이가 있는데요.
- 타입을 확장하는 방식(extends, &)
- 같은 이름을 중복선언 시 작동 방식 등 

저는 얼마 전까지는 객체를 선언할 때 아래의 이유로 interface를 사용하는 것이 더 낫다고 생각했습니다.
- 컴파일 시의 성능
- extends를 사용할 때 호환되지 않는 속성을 선언하면 에러로 알려줌(책에 있는 내용)
- 선언적 확장이 가능하여 같은 이름의 중복 선언이 가능함
-> 타입과 인터페이스의 차이에 대한 [참고 글](https://github.com/junh0328/prepare_frontend_interview/blob/main/cs.md#%ED%83%80%EC%9E%85%EA%B3%BC-%EC%9D%B8%ED%84%B0%ED%8E%98%EC%9D%B4%EC%8A%A4)

그런데 현업 코드를 보니 컴포넌트 props의 타입으로 interface가 아닌 type을 사용하고 있었습니다!
그 이유를 알아보니 React 개발 환경에서는 type이 더 적절하다고 생각하기 때문이었습니다.
- React 개발에서는 interface의 선언적 확장이 별로 유용하지 않음
- 대신 type의 &와 |을 사용할 수 있음이 더 자유롭게 타입을 aliasing하기에 좋음
- 기타 등등
-> 자세한 내용은 [참고 글](https://medium.com/@koss_lebedev/type-aliases-vs-interfaces-in-typescript-based-react-apps-e77c9a1d5fd0)

물론 이것도 하나의 의견일 뿐이라고 생각합니다! (면접에서 type, interface에 대해 물어보면 그냥 전형적으로 객체 선언 시에는 interface가 낫다고 대답하는게 나을지도,,)
그래도 둘의 차이를 좀 더 깊게 이해하기에 도움이 된 것 같아 공유해봅니다!!😃