# Debounce와 Throttling

### 디바운싱(Debouncing)

연이어 발생한 이벤트를 하나의 그룹으로 묶어서 처리하는 방식으로, 주로 그룹에서 마지막, 혹은 처음에 처리된 함수를 처리하는 방식으로 사용되곤 한다.

**debounce**에서 bounce는 스위치들이 접점에서 떨어지거나 붙는 시점에 물리적으로 미세하게 여러번의 on/off가 되는 현상을 말한다.

프론트엔드에서는 resize 이벤트나, input 이벤트가 굉장히 많은 이벤틀 발생시킨다. 이러한 여러 이벤트를 마지막에 한번만 발생시키게 하고 싶을 때 debounce를 활용할 수 있다.

### 쓰로틀링(Throttling)

연이어 발생한 이벤트에 대해, 일정한 delay를 포함시켜 연속적으로 발생한 이벤트는 무시하는 방식을 뜻한다. 즉, delay 시간동안 호출된 함수는 무시하는 케이스다.

**Throttling**은 목을 조르다의 의미를 가지고 있지만 컴퓨터 사이언스에서는 성능을 조절할 때 등의 의미로 사용된다.

Throttling도 debounce와 마찬가지로 굉장히 많은 이벤트를 발생시키는 코드에서 사용된다. Throttling은 마지막에 한번이 아닌 주기적으로 이벤트가 발생해야 하는 경우 사용한다.


## 디바운싱 예제
1초라는 시간 안에 지속적으로 스크롤이 일어나면 setTimeout의 콜백이 호출되지 않고 계속 clear 된다.
1초가 지날 동안 스크롤 이벤트가 없었다면 setTimeout의 콜백이 호출된다.
```js
let debounce;

document.addEventListener('scroll', () => {
  if (debounce) {
    clearTimeout(debounce);
  }

  debounce = setTimeout(() => {
    console.log('호출 완료!');
  }, 1000);
});

```

## 쓰로틀링 예제
첫 스크롤 이벤트가 일어나고 1초 동안 같은 스크롤 이벤트는 무시하도록 구현한 코드이다.
```js
let throttle;

$searchInput.addEventListener('scroll', () => {
  if (!throttle) {
    throttle = setTimeout(() => {
      throttle = null;
      console.log('호출 완료!');
    }, 1000);
  }
});
```