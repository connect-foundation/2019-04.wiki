# About React Development Server

## Webpack
- Concepts
  - At its core, webpack is a static module bundler for modern JavaScript applications. When webpack processes your application, it internally builds a dependency graph witch maps every module your project needs and generates one or more bundles.
  - 웹팩은 애플리케이션에서 필요한 모든 모듈을 매핑하여 하나의상의 번들파일을 생성한다.
- Property
  - Entry
    - An entry point indicates which module webpack should use to begin building out its internal dependency graph. webpack will figure out which other modules and libraries that entry point depends on (directly and indirectly).
    - By default its value is ``./src/index.js``, but you can specify a different (or multiple entry points) by setting an **entry** [property in the webpack configuration.](https://webpack.js.org/configuration/entry-context/#entry)
    - entry point는 웹팩 번들링을 시작하는 시작 파일이다 (애플리케이션의 시작이다.)
    - entry point는 기본적으로 ``./src/index.js``를 사용하지만 설정파일에서 설정할 수 있다.
    - 여러개의 entry points를 가지는 것도 가능하다.
  - Output
    - The output property tells webpack where to emit the bundles it creates andhow to name these files. It defaults to ``./dist/main.js`` for the main output file and to the ``./dist`` folder for any other generated file.

    Example
    ```javascript
    module.exports = {
        output: {
            path: path.resolve(__dirname, 'dist'),
            filename: 'my-first-webpack.bundle.js'
        }
    };
    ```
    - output 속성은 번들링 된 파일을 저장할 위치를 설정한다.
  - [Loaders](https://webpack.js.org/concepts/loaders/)
    - Out of the box, webpack only understatns JavaScript and JSON files. Loaders allow webpack to process other types of files and convert them into valid moudles that can be consumed by your application and added to the dependency graph.

    Example
    ```javascript
    module.exports = {
        module: {
            rules: [
                { test: /\.txt&/, use: 'raw-loader'}
            ]
        }
    };
    ```
    - 기본적으로 웹팩은 자바스크립트와 JSON파일만 사용 가능하다. Loader는 웹팩이 어플리케이션에서 사용하는 다른 타입의 파일을 사용하도록 도와준다.
    - 자세한 Loader의 사용법 및 종류는 링크 참조
  - [Plugins](https://webpack.js.org/concepts/plugins/)
    - While loaders are used to transform certain types of modules, plugins can be leaveraged to perform a wider range of tasks like bundle optimization, asset management and injection of enviroment variables.
    - In order to use a plugin, you need to ``require()``it and add it to the ``plugins`` array. Most plugins are customizable through options. Since you can use a plugin multiple times in a config for different purposes, you need to create and instance of it by calling it with the ``new``operator
    - [plugin list](https://webpack.js.org/plugins/)

    Example
    ```javascript
    const HtmlWebpackPlugin = require('html-webpack-plugin'); //installed via npm
    const webpack = require('webpack'); //to access built-in plugins

    module.exports = {
        plugins: [
            new HtmlWebpackPlugin({template: './src/index.html'})
        ]
    };
    ```
    - Loader들은 웹팩에서 다른 타입의 파일들을 지원한다면, plugin은 번들의 최적화, 자원 관리, 환경 변수의 주입등 성능과 관련된 더 넓은 범위를 지원한다.
    - plugin을 사용하기위해서는 plugin을 require() 함수를 통하여 불러 온 뒤 plugins 배열에 new 키워드를 사용하여 사용할 수 있다. 많은 수의 plugin들은 옵션을 통해 커스터마이징이 가능하다. 
  - [Mode](https://webpack.js.org/configuration/mode/)
    - By setting the **mode** parameter to either ``development``, ``production`` or ``none``, you can enable webpack's built-in optimizations that correspond to each enviroment. The default value is ``production``.
  
    |Option|Description|
    |--------|------------|
    |development|Sets ``process.env.NODE_ENV`` on ``DefinePlugin`` to value developent. Enables ``NamedChunksPlugin`` and ``NamedMoudlesPlugin``.|
    |production|Sets ``process.env.NODE_ENV`` on ``DefinePlugin`` to value ``production``. Enables ``FlagDependencyUsagePlugin``, ``FlagIncludedChunksPlugin``, ``ModuleConcatenationPlugin``, ``NoEmitOnErrorsPlugin``, ``OccurrenceOrderPlugin``, ``SideEffectsFlagPlugin`` and ``TerserPlugin``.|
    |none|Opts out of any default optimization options|

webpack.config.js 예시
```javascript
const webpack = require('webpack');
const plugin = require('plugin');

moudle.exports = {
    mode: 'production',
    entry: ['./src/index.js', './src/entry2.js'],
    output: {
        path: path.resolve(__dirname, 'dist'),
        filename: '[name]'
    },
    module: {
        // Loaders
        rules: [
            // extension test > 파일의 타입에 따라 loader를 설정해준다.
            { test: /\.css/, use: 'style-loader' },
            { test: /\.jsx/, use: 'raw-loader' }
        ]
    },
    plugins: [
        new plugin({option : optionValue})
    ]
}
```

### [webpack-dev-server](https://webpack.js.org/configuration/dev-server/)
```javascript
const path = require('path');

module.exports = {
    //...
    devServer: {
        contentBase: path.join(__dirname, 'dist'),
        compress: true,
        port: 9000
    }
}
```


## babel
### What is Babel?
#### Babel is a JavaScript compiler
Babel is a toolchain that is mainly used to convert ECMAScript 2015+ code into a backwards compatible version of JavaScript in current and older browsers or enviroments.
- Transform syntax
- Polyfill features that are missing in your target enviroment (through @babel/polyfill)
- Source code transfomations (codemods)

Babel은 자바스크립트 컴파일러입니다!
바벨은 ECMAScript 2015+ 코드를 옛날 브라우저나 환경에서 작동할 수 있도록 이전의 자바스크립트 버전으로 컴파일 합니다.
- 문법 변환

### [@bable/react*](https://babeljs.io/docs/en/babel-preset-react#docsNav)


### reference
[모듈화 도구, webpack](https://d2.naver.com/helloworld/0239818)
[Speeding up webpack!](https://medium.com/onfido-tech/speed-up-webpack-ff53c494b89c)
