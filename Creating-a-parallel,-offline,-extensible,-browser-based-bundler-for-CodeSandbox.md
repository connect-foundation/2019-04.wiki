###### 2017.8.27 - ✏️Ives van Hoorne
# [Creating a parallel, offline, extensible, browser based bundler for CodeSandbox](https://codesandbox.io/post/creating-a-parallel-offline-extensible-browser-based-bundler-for-codesandbox)

CodeSandbox를 처음 시작할 때, React 개발에 전적으로 집중했다. 처음에는 이름을 `CodeSandbox` 가 아니라 `ReactSandbox`로 지정했지만, 마지막에 라이브러리를 `CodeSandbox` 로 변경하여 다른 라이브러리로 확장 할 수있었다. 우리가 이제 그 점에서 성공했다고 자랑스럽게 생각한다.

지난 주부터 우리는 다른 라이브러리들에 대한 지원을 천천히 시작했다. 이제 React, Vue 및 Preact 템플릿을 지원하고 Angular, ReasonML 및 Svelte를 지원할 계획이다 이를 위해 번들러를 처음부터 다시 작성해야했다. 이 글에서는 새로운 번들러가 어떻게 구축되었고 어떤 결정을 내렸는지 설명하겠다.

## Past

우리가 사용한 첫번째 번들러는 매우 원시적이었다. 요청된 각 파일에 대해 먼저 파일을 변환하고, 평가한 다음, 결과를 캐시한다. 파일이 변경되면 해당 파일에 종속된 모든 파일의 캐시를 버리고 다시 번들링을 시작한다. 이것은 `Babel`에서는 작동했지만 Sass와 같은 `비동기 변환`이 필요한 다른 로더에서는 작동하지 않는다. 예를 들어, `vue`와 같은 `transpiler`를 생성하는 것은 이전 시스템에서 더 어려워졌다. `Vue`와 같은 라이브러리를 지원하려면, 번들링 프로세스를 다시 생각해야한다는 것이 분명해졌고, 번들러를 향상시킬 수 있는 계기가 되었다.

### webpack in the browser
첫 번째 아이디어는 브라우저에서 웹팩을 작동시키는 것이었다. 기존의 거의 모든 CLI는 이미 웹팩을 사용하고 있으며, 이미 웹팩에서 작동하는 경우 새 로더를 추가 할 필요가 없다. 다운로드 기능을 위해 `webpack.config.js`로 내보내는 것도 쉬웠으며, 사용자는 자신의 `config`를 제공 할수 있었다. 나에게도 완벽한 시나리오처럼 들렸다. 그것은 너무 좋게 들렸고, 그리고 밝혀졌다.

브라우저에서 `webpack`을 실행하고 있지만, 번들 크기는 3.5MB 이다. 나는 많은 `polyfill( 웹 개발에서 기능을 지원하지 않는 웹 브라우저 상의 기능을 구현하는 코드)`을 제공해야했고, 컴파일은 동적 요구로 인해 수십 개의 경고를 던졌다. 게다가, 로더의 절반만 작동했다. `webpack`은 `node` 환경을 가정하고, 해당 환경을 시뮬레이트하는데 드는 비용이 너무 크다고 느껴졌다. 두 번째 이유는 CodeSandbox가 매우 구체적인 플랫폼이므로, 번들러를 직접 `build`하면 해당 플랫폼에 대해 완전히 최적화 할 수 있다.

### webpack Loader API in the browser
두 번째 아이디어는 custom 번들러를 구축하는 것이지만, `webpack`에 매우 가까운 `loader API`를 사용하는 것이다. 이것의 장점은 번들러가 `webpack`처럼 느껴지지만, 브라우저 환경에 최적화되어 있다는 것이다. 로더 작성은 매우 쉽다. 기존 `webpack loader`를 가져 와서 모든 SSR, 노드 및 프로덕션 로직을 제거하면 CodeSandbox에서 작동한다. 또 다른 큰 장점은 브라우저 환경을 가정하여, `Web Workers`, `Service Workers` 및 코드 분할과 같은 브라우저 API를 마음대로 사용 할 수 있다는 것이다.

## Implementation
실제 구현을 위해 `webpack`을 사용하는 `close loader API`의 외관을 통해 두 가지 장점에 모두 달성하려고 했다. 첫 번째 번들러보다 빠르게 작동하고, 오프라인으로 작동하며, 확장 가능해야한다. 최종 번들러는 `configuration`, `transpilation` 및 `evalution`의 세 단계를 구분한다.

### Configuration
새 번들러는 템플릿을 염두에 두고 작성되었다. 모든 템플릿 (현재 React, Vue 및 Preact)에 대해 새로운 `preset(어떤 특별한 기능이 자동적으로 행해지도록 한 장치)`을 정의한다. 이 `preset`에는 `webpack` 구성에서 찾을 수있는 구성 (별칭, 기본 `loaders` 및 기본 `extensions`)이 포함되어 있다. `preset`의 기능은 파일 유형에 사용되는 `loader` 및 파일 분석 방법을 반환하하는 것이다. Preact의 Preset은 다음과 같다.

```javascript=
import babelTranspiler from '../../transpilers/babel';
import jsonTranspiler from '../../transpilers/json';
import stylesTranspiler from '../../transpilers/css';
import sassTranspiler from '../../transpilers/sass';
import rawTranspiler from '../../transpilers/raw';
import stylusTranspiler from '../../transpilers/stylus';
import lessTranspiler from '../../transpilers/less';

import asyncTranspiler from './transpilers/async';

import Preset from '../';

const preactPreset = new Preset(
  'preact-cli',
  ['js', 'jsx', 'ts', 'tsx', 'json', 'less', 'scss', 'sass', 'styl', 'css'],
  {
    preact$: 'preact',
    // preact-compat aliases for supporting React dependencies:
    react: 'preact-compat',
    'react-dom': 'preact-compat',
    'create-react-class': 'preact-compat/lib/create-react-class',
    'react-addons-css-transition-group': 'preact-css-transition-group',
  }
);

preactPreset.registerTranspiler(module => /\.jsx?$/.test(module.title), [
  {
    transpiler: babelTranspiler,
    options: {
      presets: [
        // babel preset env starts with latest, then drops rules.
        // We don't have env, so we just support latest
        'latest',
        'stage-1',
      ],
      plugins: [
        'transform-object-assign',
        'transform-decorators-legacy',
        ['transform-react-jsx', { pragma: 'h' }],
        [
          'jsx-pragmatic',
          {
            module: 'preact',
            export: 'h',
            import: 'h',
          },
        ],
      ],
    },
  },
]);

preactPreset.registerTranspiler(module => /\.s[a|c]ss/.test(module.title), [
  { transpiler: sassTranspiler },
  { transpiler: stylesTranspiler },
]);

preactPreset.registerTranspiler(module => /\.less/.test(module.title), [
  { transpiler: lessTranspiler },
  { transpiler: stylesTranspiler },
]);

preactPreset.registerTranspiler(module => /\.json/.test(module.title), [
  { transpiler: jsonTranspiler },
]);

preactPreset.registerTranspiler(module => /\.styl/.test(module.title), [
  { transpiler: stylusTranspiler },
  { transpiler: stylesTranspiler },
]);

// Support for !async statements
preactPreset.registerTranspiler(
  () => false /* never load without explicit statement */,
  [{ transpiler: asyncTranspiler }]
);

// This transpiler is backup for all other files
preactPreset.registerTranspiler(() => true, [{ transpiler: rawTranspiler }]);

export default preactPreset;
```

### Transpliation
`Transpliation`은 가장 중요한 단계이다. 이름에서 알 수 있 듯, 변환하는 것을 수행하지만, 의존성 그래프를 작성하는 것도 담당한다. 변환된 모든 파일에 대해 AST를 통과하고, 모든 require 문을 검색하여, 트리에 추가한다. 이것은 `.js` 파일뿐만 아니라 `TypeScript`, `Sass`, `LESS` 및 `Stylus` 파일에서도 발생한다. 변환이 진행되는 동안 트리를 구축하면, AST를 한 번만 빌드하면 된다.

변환 된 출력은 `TranspiledModule`에 저장된다. 파일은 다른 방식으로 필요할 수 있으므로, 하나의 파일은 여러 `TranspiledModules`와 연관 될 수 있다. 예를 들어, `require ( 'raw-loader! ./ Hello.js')`는 `require ( './ Hello.js')`와 다르다.

### Web Workers
매우 중요한 개선 사항은 코어 수에 따라 거의 모든 `transpilation`이 `web worker` 풀 관리자를 사용하여 동시에 발생한다는 것이다. 이는 `transpilation`에 별도의 스레드를 사용하는 것을 의미하며, `transpilation`은 기본적으로 병렬로 수행된다. 이렇게 하면 UI 스레드에서 `load`가 제거되고 (지연이 줄어듦), `transpilation` 시간이 크게 향상된다. 나의 경우 `transpilation` 시간 (로딩 시간)이 2-4 배 짧았다. `Transpilation`은 이 세 가지 중 유일한 비동기 단계다.

### Code Splitting
모든 `loader`는 사용량에 따라 동적으로 로드된다. 프로젝트에 `JavaScript` 파일만 포함된 경우, `Babel Loader`만 다운로드한다. `transpilers`가 매우 큰 경향이 있기 때문에, 많은 시간과 대역폭을 절약 할 수 있다.

### Offline Support
번들러의 요구 사항 중 하나는 오프라인으로 작업하는 것이므로, 사용하지 않는 모든 `loader`는 여전히 `service worker`에 의해 백그라운드에서 다운로드한다. 프로젝트에서 작업하는 동안은 외부 의존성이 없으므로 `transpiler`를 다운로드 한 후, 언제 어디서나 오프라인으로 `bundling` 할 수 있다.

### Evalutation
이 `bundler`를 `'bundler'` 라고 했지만, 실제로는 번들링이 발생하지 않는다. 우리는 이미 모든 코드에 접근할 수 있으므로, 남은 유일한 작업은 올바른 파일인지 평가하는 것이다. `entry point`는 간단한 `eval`을 사용하여 평가되며, 올바른 `TranspiledModule`을 해결하고 이를 평가하거나 캐시가있는 경우 이를 반환하는 `stubbed` 한 요구 사항을 제공한다.

### Hot Module Reloading
`transpilation` 및 `evaluation` 결과가 캐시된다. 파일이 변경되면, 해당 파일의 `transpilation`과 해당 파일 및 모든 부모 (해당 파일이 필요한 모든 파일)의 `compilation`을 버린다. 그 시점에서, 우리는 `entry point` 에서 다시 `transpile` 하고 `evaluate` 한다. 실제 `HMR` 솔루션과 동일한 구현이 아니기 때문에, `HMR`을 따옴표로 묶었습니다. 우리는 `module.hot`을 가지고 있지 않는다. 왜냐하면 `HMR`이 프로젝트서 작동하도록 설정하는 것이 필요하기 때문에 즉시 사용할 수 있기를 원했다. (수정 : 이제 CodeSandbox 2.5부터 `module.hot`을 지원한다!)

## Conclusion
이 번들러는 우리가 더 많은 것을 할 수게 하고, 이전 버전보다 훨씬 빠르기 때문에 자랑스럽다. 새로운 구현으로 우리는 두 가지 장점을 모두 갖추고 있다. 우리는 `webpack`으로 `API surface`에 가깝고 CodeSandbox 및 브라우저에 최적화되어 있다. 물론 `webpack`과 같은 다른 솔루션만큼 고급은 아니지만, CodeSandbox에 적합해졌다. 이제 새로운 템플릿을 추가하는 데 1시간 이상 걸리지 않으며, `loader`는 `webpack`에서 쉽게 포팅 할 수 있다. 이것은 미래의 우리를 매우 유연하게 만든다.

### Performance
새로운 번들러로 성능도 향상되었다. `transpiler` 를 다운로드해야 하기 때문에, 초기 로드 시간이 상당히 길 수 있다. 모든 `transpiler` 는 `service woker` 또는 브라우저 캐시를 사용하여 캐시되므로, 두 번째 시도에서는 훨씬 빠르다. Macbook 2015에서 초기 컴파일은 1초에서 2초 사이 이며, 모든 재컴파일에는 35에서 40 밀리초가 걸린다. 이러한 테스트는 `TouxMVC의 Redux 구현`에서 실행되었다. 이제 의존성을 가져 오는 동안 `transpilation`은 이미 시작되었고, `transpilation` 이 별도의 스레드에서 병렬로 발생하기 때문에 더 빨라졌다.

### Source
당신이 소스를 보고 싶다면, [여기](https://github.com/codesandbox/codesandbox-client/blob/52b5cc248fe25fd37de034d5a39a286e395817e3/packages/app/src/sandbox/eval/manager.js)서 소스를 찾을 수 있다. 이것은 `Manager` 클래스이며 S프로젝트, `Preset` 및 모든 `TranspiledModules` 를 연결한다.

## Future
새로운 번들러는 많은 흥미로운 가능성을 열어준다. 가장 큰 두 가지는 사용자 정의 템플릿 지원과 완전한 오프라인 지원이다.

### Custom Template Support
우리는 이제 `Sass` 및 `TypeScript`와 같은 모든 `loader`를 가지고 있으며, React 프로젝트에 대한 `lock` 을 해제 할 수 있다면 좋을 것이다. `loader` 와 커스텀 `Babel` 구성과 같은 것들을 지정할 수있는 프로젝트를 꺼내는 버튼이 있어야한다. 이를 위한 주요 작업은 이미 완료 되었으므로, 지원할 API만 있으면 된다.

### Full Offline Support
모든 것이 이미 오프라인에서 작동하지만, 완전한 오프라인 지원을 위해서는 프로젝트를 오프라인으로 저장할 수 있어야 한다. 이것은 프로젝트를 영원히 오프라인으로 작업하고, 원할 때마다 CodeSandbox에 업로드 할 수 있게 한다. 인터넷 연결이 필요한 유일한 기능은 `npm 의존성`이지만 이미 모든 npm 결과를 캐시한다. 여행 또는 항공편을 계획할 때도 사용할 수 있게 하기 위해 `npm 조합`을 미리 캐시 할 수있는 옵션이 제공된다.