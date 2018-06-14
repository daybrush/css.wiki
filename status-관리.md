egjs-infinitegrid 3.X과 react-infinitegrid 1.x 릴리즈를 하면서 처음 시도했던 status관리 방법을 공유합니다.

## 기존 관리
```js
const DONE = 0;
const APPEND = 1;
const PREPEND = 2;
const PROCESSING_APPEND = 3;
const PROCESSING_PREPEND = 4;
const LOADING_APPEND = 5;
const LOADING_PREPEND = 6;

this._status.processing = DONE;
this._status.loading = DONE;
```

**infinitegrid 데이터처리 순서를 보면**

1. lock data loading
2. lock data adding
3. lock data processing
4. unlock data adding, processing
5. unlock data loading

**이 순서를 코드로 나타내면**
```js
loading = LOADING_APPEND; // or LOADING_PREPEND
const datas = await fetch();

processing = APPEND; // or PREPEND
append(datas);

processing = PROCESSING_APPEND; // or PROCESSING_PREPEND;
await process(datas);

processing = DONE;
loading = DONE;
```
* loading과 processing은 데이터 로딩과 데이터 프로세싱을 위한 비동기로 들어오는 데이터를 동기적으로 처리할 수 있는 status이다.

## 불편한 점?
1. loading도 처음엔 processing에 포함 될 뻔도 했었고 이미지 프로세싱 변수도 만드려고 했다.
	* LOADING_PROCESSING_APPEND
	* LOADING_PROCESSING_PREPEND
	* isImageProcessing = true;
2. status가 여러 갈래로 나뉠수록 비효율적으로 변하거나 변수가 많아질 수 있다.

## 개선
* status가 많아지고 비교문이 기하급수적으로 많아지는 것을 막고 통합하자는 생각을 했다.
* java android를 하면서 생각난 flag방식을 도입했다.
```js
// ex
addFlags(ACTION_VIEW | ACTION_INTENT);
```

### flag
```js
const DONE = 0;
const APPEND = 1;
const PREPEND = 2;
const PROCESS = 4;
const LOADING_APPEND = 8;
const LOADING_PREPEND = 16;

this._status.processing = DONE;
```
* flag 방식은 2진수를 사용하고 각각의 flag들은 서로 침범하지 않는다.
* 오직 연산자를 이용해 flag를 활성화 / 비활성화 할 수 있다.

### status 활성화
```js
// 기존
loading = LOADING_APPEND;
processing = APPEND;
processing = PROCESSING_APPEND;

// flag
processing |= LOADING_APPEND;
processing |= APPEND;
processing |= PROCESS;
```
or 연산자인 | 를 이용해 status를 활성화 시킬 수 있다.

### status 비활성화
```js
// 기존
processing = DONE;
loading = DONE;

// flag
processing |= ~(APPEND | PROCESS);
processing |= ~LOADING_APPEND;
// 또는
processing = DONE;
```
1의 보수 ~ 연산자를 이용해 status를 비활성화 시킬 수 있다.
### status 비교문
processing이 APPEND 상태인지 확인하는 비교문이다.
```js
// 기존
if (processing === APPEND || processing === PROCESSING_APPEND) {}

// flag
if (processing & APPEND) {}
```
로딩 상태이면서 processing이 APPEND인지 확인하는 비교문이다.
```js
// 기존
if (loading && (processing === APPEND || processing === PROCESSING_APPEND)) {}

// flag
if (processing & (LOADING_APPEND | APPEND)) {}
```
processing이 DONE인지 체크한다.

```js
// 기존
if (processing === DONE && loading === DONE) {}

// flag
if (processing === DONE) {}
```
and 연산자인 &를 이용해 status가 활성화돼있는지 확인할 수 있다.


## 장점
* 변수가 줄어든다.
* 경우의 수 관리가 좋다.
## 단점
* 연산이 많아질 수 있다.
* 비교문이 짧은 경우도 있지만 오히려 더 긴 경우도 있다.

