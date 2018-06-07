egjs-infinitegrid 3.X과 react-infinitegrid 1.x 릴리즈를 하면서 처음 시도했던 status관리 방법을 공유합니다.

### 기존 관리
```js
this._status.isProcesing = true;
this._status.isProcesing = false;
this._status.isLoading = true;
this._status.isLoading = false;
this._status.isAppend = true;
this._status.isAppend = false;
```
기존 관리 방법은 status에 필요한 변수를 하나씩 추가하면서 썼다.
로딩상태인가? 프로세싱 상태인가? append냐 / prepend냐 체크를 하는 변수가 3개가 추가 되었다.

infinitegrid 데이터처리 순서를 보면

1. Loading(data loading lock)
2. append / prepend (add data lock)
3. Processing(data processing lock)
4. append, prepend, Processing (add data, data processing unlock)
5. Loading (data loading unlock)

status관리에 있어 순서적으로 적용되고 있다.

### 불편한 점?
1. status 변수가 많아 지는 것 뿐이다.

### 개선
* java android를 하면서 생각난 flag방식을 도입했다.
```js
addFlags(ACTION_VIEW | ACTION_INTENT) // ex
```