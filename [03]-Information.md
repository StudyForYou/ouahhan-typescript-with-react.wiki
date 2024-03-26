***
# 📎 Information 
💙참고하면 좋은 심화자료 <br/> 
💜개념 이해에 도움이 되는 자료 <br/> 
💚질문, 논의 사항 외 정보 전달 목적의 글 

***

```tsx
type MetaDataProps {
	author: string; //작성자
	createdAt: string; //문서 작성 날짜
	studiedAt: string; //스터디 날짜
	chapter: number; //해당 장
	description: string; //제목이나 한줄요약, 혹은 한줄설명
	}

//예시

const metadata: MetadataProps = {
	author: "혜윤",
	createdAt: 2024-03-27,
 	studiedAt: 2024-03-11,
	chapter: 3,
	description: "Type과 Interface는 각각 언제 사용하는 걸까?"
	}
```