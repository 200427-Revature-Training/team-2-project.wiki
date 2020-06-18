npm install react-router react-router-dom 		/*Routing*/
npm install --save-dev @types/node @types/react @types/react-router-dom @types/react-router

*remote folder: npm install axios
npm install --save-dev @types/axios

npm tslint --init   /*installs tslint.json*/
npm install		/*to install node_modules for package.json edits*/



============================

-Package.json file:
"scripts": {
    "start": "nodemon ./src/app.ts",
    "test": "jest --verbose --watch --coverage --watchAll"

-.gitignore:
.vscode/
node_modules/

-tsconfig.js:
{
    "compilerOptions": {
        "module": "commonjs",
        "esModuleInterop": true,
        "target": "es6",
        "emitDecoratorMetadata": true,
        "experimentalDecorators": true,
        "noImplicitAny": false,
        "moduleResolution": "node",
        "sourceMap": true,
        "outDir": "dist",
        "baseUrl": "./",
        "rootDirs": [".", "src"],
        "paths": {
            "*": [
                "node_modules/*",
                "src/types/*"            ]
        },
    },
    
    "include": [
        "src/**/*",
        "src/util/*.d.ts"
    ]
}


jest.config.ts:
module.exports = {
    'transform': {
        '^.+\\.tsx?$': 'ts-jest'
    },
    'testRegex': '(/test/.*|(\\.|/)(test|spec))\\.(jsx?|tsx?)$',
    'moduleFileExtensions': [
        'ts',
        'tsx',
        'js',
        'jsx',
        'json',
        'node'
    ],
    'globals': {
        'ts-jest': {
            'userBabelrc': true
        }
    }


jest.config.js:
module.exports = {
    /* Delegate to ts-jest - most configuration will be in jest.config.ts */
    preset: 'ts-jest',
    testEnvironment: 'node',
};