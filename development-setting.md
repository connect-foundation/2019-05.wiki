

## 개발 셋팅
- IDE는 자유롭게 채택한다.
    - VS Code, Intellij, WebStorm...
- Code style
    - ESLint
        - code style: airbnb
    - Prettier
        ```json
        // .prettierrc setting

      {
            "trailingComma": "es5",
            "tabWidth": 2,
            "semi": true,
            "singleQuote": true,
            "jsxSingleQuote": false,
            "bracketSpacing": false,
            "arrowParens": "always",
            "jsxBracketSameLine": false
      }
        ```
- Tool version
    - node : LTS 버전(12.13.0)
    - npm : 최신 버전(작성시 최신 버전 : 6.12.1)
        ```terminal
        npm install -g npm
        ```
