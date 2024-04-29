# cardslider 에러 이슈
 ### **문제 상황** : cardslider에서 발생한 에러로 인해 이 컴포넌트의 부모인 list 페이지에 접속할 수 없음
   * **발생한 현상(트러블)** : cardslider 내에서 쓰이지 않는 removeEventListener의 호출로 인한 에러 발생
 
### **트러블 원인 추론**

  더이상 불러올 카드 데이터가 없으면 우측 버튼이 사라지게 하기 위해 이벤트를 초기화하는 removeEventListener를 추가했는데 사용되지 않아 에러 발생

### **해결 방법**
  * removeEventListener 주석 처리

![image](https://github.com/Codeit-Sprint-Part2-5team/Rolling/assets/125109615/bbdc831d-f24e-48c9-b615-7689e841c209)

  * 자식 배열의 길이에 따라 버튼 가시성 조절
````
useEffect(() => {
  if (
    sliderRef.current &&
    children.length * (cardFolderWidth + gap) > sliderRef.current.offsetWidth
  ) {
    setShowRightButton(true);
  } else {
    setShowRightButton(false);
  }
}, [children, cardFolderWidth, gap]);
````
 
  - children 배열의 길이와 카드 폴더의 너비, 간격 등을 고려하여 오른쪽 버튼을 표시할지 여부를 결정함 
  - 카드 데이터가 슬라이더의 너비를 넘어가면 오른쪽 버튼을 보여줌
  - 카드 데이터가 모두 로드되어 슬라이더 너비를 넘지 않는 경우에는 오른쪽 버튼이 사라지게 됨

### 결과물
![image](https://github.com/Codeit-Sprint-Part2-5team/Rolling/assets/125109615/aa5b4c1b-67e2-49a0-9368-0c071ceb0ef2)

불러올 카드 데이터의 유무에 따라 버튼의 가시성이 조절된다.

