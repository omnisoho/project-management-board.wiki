    rules: {
      'no-template-curly-in-string': 'error', // Disallow template literal placeholder syntax in regular strings
      camelcase: ['error', { ignoreGlobals: true }], // Enforce camelcase naming convention
      'max-depth': ['error'], // Enforce a maximum depth that blocks can be nested
      'max-nested-callbacks': ['error', { max: 4 }], // Enforce a maximum depth that callbacks can be nested
      'prefer-arrow-callback': 'error', // Require using arrow functions for callbacks
      'prefer-const': 'error', // Require const declarations for variables that are never reassigned
      'prefer-template': 'error', // Require template literals instead of string concatenation
      'sort-imports': 'error', // Enforce sorted import declarations within modules
      'no-loop-func': 'warn', // Disallow function declarations and expressions inside loop statements
    },

**camelcase**

const my_variable = 'value'; //_snakecase_
![image](https://github.com/user-attachments/assets/f772267c-b07f-4027-bac0-cb98f6aa9d12)


**sort-imports**
![image](https://github.com/user-attachments/assets/96002416-201d-4179-8700-fc2d85dcf28d)