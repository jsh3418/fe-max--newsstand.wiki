Flux에서 가장 중요한 개념은 데이터가 한 방향으로 흐른다는 것이다.(단방향 데이터 흐름, unidirection data flow)

## Flux Parts
- Dispatcher
- Store
- Action
- View

## Dispatcher
- Dispatcher는 Action을 받고 Dispatcher에 등록된 Store로 작업을 전달한다.
- 모든 Store는 모든 Action을 받는다.
- 각 애플리케이션에는 하나의 싱글톤 Dispatcher만 있어야 한다.

## Store
- Store는 애플리케이션의 데이터를 보유한다.
- Store는 dispatcher에 등록하여 Action을 받을 수 있다.
- Store의 데이터는 오직 Action에 대한 응답을 통해서만 변경되어야 한다.
- Store에는 공개된 setter는 없고, getter만 있어야 한다.
- Store는 어떤 Action에 응답할지를 결정한다.
- Store의 데이터가 변경될 때마다 "Change" 이벤트를 발생해야 한다.
- 한 애플리케이션에는 여러 개의 스토어가 있어야 한다.

## Actions
- Action은 애플리케이션의 내부 API를 정의한다.
- Action은 애플리케이션과 상호작용하는 방식을 캡처한다.
- Action은 단순하게 타입과 일부 데이터를 담는다.
- Action은 설명적이어야 한다. 구현 세부 정보를 설명해서는 안된다. type에 동작을 명확하게 설명해야 한다. 반면에, 구현 세부 사항을 설명해서는 안된다.


## Views
- View는 Store의 상태에 따라 표시된다.
- View가 Store의 데이터를 사용하는 경우 Store의 "change" 이벤트를 구독해야 한다. 그래야 Store에서 변경 사항을 내보낼 때 새 데이터를 가져와 재렌더링을 할 수 있다.
- Action은 일반적으로 사용자가 인터페이스와 상호 작용할 때 view에서 dispatch한다.

## 데이터의 흐름
1. View는 Action을 Dispatcher를 통해 보낸다.
2. Dispatcher는 모든 Store에 Action을 보낸다.
3. Store는 Data를 View로 보낸다.

![image](https://github.com/jsh3418/fe-max--newsstand/assets/57666791/f66c23d8-7706-4220-9a8c-ed89aa5d4c60)

