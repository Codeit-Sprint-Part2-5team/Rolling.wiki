# 무한스크롤 시 api를 여러 번 호출하는 이슈

<br>

## 문제 상황

- 무한스크롤로 데이터가 모두 나온 이후에도 스크롤에 반응하여 api를 계속 호출하여 성능 저하에 영향을 미칠 수 있음
- <a href="https://github.com/Codeit-Sprint-Part2-5team/Rolling/pull/49/commits/935be53feb51cfd7d0929158c271f616a62cb698"> 해당 커밋 링크 </a>

<br>

## 문제 원인 추론

- 무한스크롤을 Scroll 이벤트를 사용하여 구현하였는데, 이미 스크롤로 데이터를 모두 불러온 상태임에도 스크롤의 위치와 전체 페이지의 높이에 따라 api를 호출하도록 코드를 작성하여서 그 조건만 적용되면 데이터 상태와 상관없이 계속해서 api를 불러왔음

```javascript
const handleScrollThrottle = throttle(() => {
  const isScrollOver = window.innerHeight + document.documentElement.scrollTop + 20 >= document.documentElement.offsetHeight;
  if (isScrollOver) {
    setIsFetching(true);
  }
}, THROTTLE_WAIT);
```
<div>
  <img width="400" src="https://github.com/Codeit-Sprint-Part2-5team/Rolling/assets/105799083/8ab18322-0060-416a-bd96-08ec1350b087">
</div>

- window.innerHeight : 브라우저 내부 창 높이 <br>
- document.documentElement.scrollTop : 컨텐츠 내에서 스크롤을 내린 만큼의 높이 <br>
- document.documentElement.offsetHeight : 컨텐츠 전체의 높이 <br>

<br>

## 해결방법

- 호출하는 데이터 개수인 dataLimit이 총 메세지 개수인 messageCount을 넘어설 경우, <br>
더 불러올 데이터가 없다는 의미이므로 더 이상 데이터를 호출하지 않도록 코드를 수정하였음

```javascript
const [messageCount, setMessageCount] = useState(); //추가

function updateFunctionOnScroll() {
  const noMoreData = messageCount && dataLimit - 9 > messageCount; //추가
  if (noMoreData) return; //추가
  setDataLimit((prev) => prev + 9);
  getMessageData(dataLimit);
  setIsFetching(false);
}

const getMessageData = async (limit) => {
  const result = await getMessageList(userId, limit);
  if (!result) return;
  const { data } = result;
  setRecipient(data);
  setMessageCount(data.messageCount); //추가
};
```

<br>

## 결과물

- 마지막까지 스크롤하여 모든 데이터를 불러온 후에는 어떤 스크롤에도 api가 호출되지 않음

https://github.com/Codeit-Sprint-Part2-5team/Rolling/assets/105799083/c14e89aa-4346-4271-a0e3-cf4dfe20fea4




