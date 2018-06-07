egjs-infinitegrid 3.X과 react-infinitegrid 1.x 릴리즈를 하면서 처음 시도했던 status관리 방법을 공유합니다.

## 기존 관리
```js
this._status.isProcesing = true;
this._status.isProcesing = false;
this._status.isLoading = true;
this._status.isLoading = false;
this._status.isLoadingAppend = true;
this._status.isLoadingAppend = false;
this._status.isProcessingAppend = true;
this._status.isProcessingAppend = false;
```
기존 관리 방법은 status에 필요한 변수를 하나씩 추가하면서 썼다.

1. 프로세싱 상태인지, 프로세싱 상태이면 append냐, prepend인지 체크하기 위해서는 변수가 2개가 필요한다.
2. 로딩 상태인지, 로딩 상태이면 append loading인지, prepend loading인지 체크하기 위해서는 마찬가지로 변수가 2개가 필요한다.
3. 전부 끝났을 땐 isProcessing과 isLoading 둘 다 false이면 끝난다.

infinitegrid 데이터처리 순서를 보면

1. Loading (append/prepend) (data loading lock)
2. append / prepend (data adding lock)
3. Processing(data processing lock)
4. append, prepend, Processing (data adding, data processing unlock)
5. Loading (data loading unlock)

status관리에 있어 순서적으로 적용되고 있다.

## 불편한 점?
1. status 변수가 많아 지는 것 뿐이다(?)

## 개선
* status가 많아지고 비교문이 기하급수적으로 많아지는 것을 막고 통합하자는 생각을 했다.
* java android를 하면서 생각난 flag방식을 도입했다.
```js
addFlags(ACTION_VIEW | ACTION_INTENT) // ex
```

### infinitegrid consts
```js
export const DONE = 0;
export const APPEND = 1;
export const PREPEND = 2;
export const PROCESS = 4;
export const LOADING_APPEND = 8;
export const LOADING_PREPEND = 16;
```
flag 방식은 2진수를 사용하고 각각의 flag들은 서로 침범하지 않는다.
오직 연산자를 이용해 flag를 활성화 / 비활성화 할 수 있다.

### status 활성화
* 기존
```js
isProcessing = true;
isAppend = true;
```
* flag
```js
processing |= APPEND + PROCESS;
```
or 연산자인 | 를 이용해 status를 활성화 시킬 수 있다.
### status 비활성화
* 기존
```js
isProcessing = false;
isAppend = false;
```
* flag
```js
processing |= ~(APPEND + PROCESS);
```
1의 보수 ~ 연산자를 이용해 status를 비활성화 시킬 수 있다.
### status 비교문
processing이 APPEND 상태인지 확인하는 비교문이다.
* 기존
```js
if (isProcessing && isAppend) {}
```
* flag
```js
if (processing & (PROCESS | APPEND) {}
```
and 연산자인 &를 이용해 status가 활성화돼있는지 확인할 수 있다.
