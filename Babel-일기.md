# version 2 webpack builder

저희는 이전에 하나의 파일을 babel을 통해 transpiling 하여 eval 명령어를 통해 실행하여 사용자가 작성한 코드가 실제로 실행되도록 하였습니다.
하지만 저희의 목표를 완수하기 위해서는 다음과 같이 객체로 이루어진 프로젝트의 코드들을 서로 참조하여 사용할 수 있어야합니다.

```javascript
const root = {
    // /src/index.js
    '/src/index': `import React from 'react'\n import ReactDOM from 'react..`
    '/src/Component': `code~~~~~~`
}
```

## 어떻게 구현할 것인가.
1. babel loader를 직접 구현한다.
    - loader를 구현하는것은 시간적으로 불가능.
2. transpiling된 결과 코드를 파싱하여 사용한다.
    - 필요한 부분을 99% 이상 확실하게 고치려면 파서를 만들어야한다.
    - 한 언어의 파서를 만드는것은 시간상 불가능.
3. transpiling된 결과 코드를 그대로 사용한다.
    - 이미 나온 결과에서 더이상 바꾸지 않아도 된다.
    - 하지만 require path문제는 ...?

#### 결과적으로 그나마 가능성이있는 3번으로 진행하는것이 그나마 현실성 있다!
그럼 바벨의 transpiling 결과를 확인해보자!

## babel-transpiling 결과
아래의 코드는 babel의 preset-env와 preset-react를 사용하여 트랜스파일링한 결과입니다.

원본
```javascript
import fact from './fact';
import fibo from './fibo';

export { fact, fibo };

```
결과
```javascript
"use strict";

Object.defineProperty(exports, "__esModule", {
  value: true
});
Object.defineProperty(exports, "fact", {
  enumerable: true,
  get: function get() {
    return _fact["default"];
  }
});
Object.defineProperty(exports, "fibo", {
  enumerable: true,
  get: function get() {
    return _fibo["default"];
  }
});

var _fact = _interopRequireDefault(require("./fact"));

var _fibo = _interopRequireDefault(require("./fibo"));

function _interopRequireDefault(obj) { return obj && obj.__esModule ? obj : { "default": obj }; }
```

### 가장 중요한 import, export
#### ``import``
##### before
```javascript
import * from './*';
```
##### after
```javascript
var _* = _interopRequireDefault(require("./*"));
```

#### 갑자기 require??
우리의 코드는 웹 브라우저(chrome 등)에서 실행되므로 ``require`` 함수는 사전에 정의되어있는 함수가 아니다.
``require``함수를 우리가 직접 정의하여 사용이 가능하다.

#### ``export``
##### before
```javascript
export { * }
``` 
##### after
```javascript
Object.defineProperty(exports, "*", {
  enumerable: true,
  get: function get() {
    return _*["default"];
  }
});
```

#### [``Object.defineProperty()``](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/Object/defineProperty)

>Object.defineProperty() 정적 메서드는 객체에 직접 새로운 속성을 정의하거나 이미 존재하는 속성을 수정한 후, 그 객체를 반환합니다.
>
바벨에서는 코드에서 export 키워드를 ``Object.defineProperty()`` 함수를 사용하여 exports 객체에 정의하여 그 객체를 반환한다.

나머지 부분의 코드는 우리가 직접 사용할 때 알지 못해도 당장 사용은 가능하다.

위 두가지 경우를 생각하여 ``require()``를 정의하여 사용하면 충분히 바벨만 가지고 웹팩과 같이 작동하게 할 수 있을것으로 판단됨.

#### ``require()``를 구현해보자!

```javascript
//코드를 담아둘 객체
const exports = {
    path: 'code~~~~~'
};

function require(path) {
	const code = exports[parsedPath];
	const result = eval(`
    (() => {
      const exports = {};
      ${code}
      return exports;
    })();`);
    
	return result;
}
```
해당 방식으로 ``require()``를 정의해두면 ``eval()``함수에서 ``require()``함수를 실행할 때 해당 코드의 객체를 반환받아 사용할 수 있게된다.

#### 문제점
##### 1. path.. path..... path!!!
보통 우리가 ``require``혹은 ``import``를 사용하는 경우 경로를 상대경로를 통해 참조하고싶은 모듈을 찾는 경우가 많다.
우리가 만든 ``require``함수와 ``exports``객체를 사용하려면 우리 프로젝트의 절대경로로 고쳐주어야 한다.

```javascript
const NODE_PATH = 'node_modules';
function pathResolver(prePath = '/', path) {
	const resolvedPath = [];
	const pathSplit = path.split('/').filter(val => val !== '');
	if (pathSplit[0] !== '.' && pathSplit[0] !== '..') {
		resolvedPath.push(NODE_PATH);
	} else {
		Object.assign(
			resolvedPath,
			prePath.split('/').filter(val => val !== '')
		);
	}
	pathSplit.forEach(dir => {
		if (dir === '.') return;
		if (dir === '..') {
			if (resolvedPath.length === 0) throw new Error('path error');
			resolvedPath.pop();
		} else resolvedPath.push(dir);
	});
	const result = resolvedPath.reduce((acc, current) => {
		if (current === '') return acc;
		acc += `/${current}`;
		return acc;
	}, '');
	resolvedPath.pop();
	const result_absol = resolvedPath.reduce((acc, current) => {
		if (current === '') return acc;
		acc += `/${current}`;
		return acc;
	}, '');
	if (exports[result] !== undefined) {
		return [result, result_absol];
	} else if (exports[`${result}/index`] !== undefined)
		return [`${result}/index`, result];
	else throw new Error('path error');
}
```
다음과 같이 path를 파싱하여 사용할 수 있을것이다. 현제 ``require()``함수를 호출한 파일의 위치와 ``require(path)``의 매개변수를 비교하여 다음 실행될 path를 관리할 수 있을것이다.

다만, 현재까지 실행된 파일들의 경로를 모두 저장해두어야 하므로, stack 자료구조에 ``require()``함수가 실행될 때 현재 실행되는 파일의 경로를 push하고 해당 파일의 실행이 종료되면 (``require()``함수가 종료되면) 해당 경로를 pop하여 사용한다면 내부에서 어떤 경로로 몇번 요청하던지 해당 파일의 경로를 정확하게 찾아갈 수 있을것이다. 

```javascript
function require(path) {
    // 경로 push
    PATH_STACK.push(ABSOLUTE_PATH);
    
    const code = exports[parsedPath];
    const result = eval(`
    (() => {
      const exports = {};
      ${code}
      return exports;
    })();`);
    
    // 경로 pop
    PATH_STACK.pop();
	return result;
}

```

##### 2. ``eval()``
지금과 같이 파일들을 코드로만 저장한다면 매번 ``eval()``함수를 실행할 것
추후 실행되지 않은 코드만 저장하는곳으로 활용하고 실제로 실행이 될 때 실핸 결과를 다른 객체에 추가적으로 저장하여 사용한다면 실행속도가 조금은 빨라질 것이다.


##### 3. @babel/preset-env 웹으로 올리기!
babel의 preset-react모듈을 웹에서 사용하는 경우에는 별다른 오류를 보이지 않았다.
하지만 preset-env모듈을 사용하려 하니 많은 에로사항이 생겼다.
대부분 ``can't not find module`` 모듈을 찾지 못하는 에러였는데, 해당 부분은 관련 모듈을 yarn add 명령어를 통해 설치하거나 json파일을 읽어오지 못하는 문제였다.

최초에는 webpack.config.js 파일에서 ``.json``파일을 추가해주는 방식으로 진행하려 했지만 소용이 없었다.

따라서 해당 오류가나는 모듈을 찾아가 확장자를 ``.js``로 변경하였더니 문제가 반쯤 해결되었다.
해당 파일을 인식할 수는 있었지만 ``export``하는 부분이 작성되있지 않아서 해당파일의 내용을 가져올 수는 없었다. 
```javascript
{
// .... json 내용 
}

```
보통 json은 위처럼 작성되어있었는데
```javascript
export default {
// .... json 내용 
}
```
최초에는 ``export default``키워드를 사용하여 해당 파일을 ``export``해주려 했지만 에러가 생겼다.
```javascript
module.exports = {
// .... json 내용 
}
```
해당내용을 ``module.exports``를 사용하니 해결되었다.. 

##### 결론
현재 임시로 dependency를 사용하지않고 html파일에서 직접 react파일을 받아오면 해당 파일을 react에서 사용할 수 있게 되었다. 하지만 어디까지나 임시적인 방편이므로 추가적인 보완이 필요하다.
