# Qué es Typescript
Esencialmente se trata de un superconjunto de Javascript, es decir, amplía Javascript con una nueva sintaxis que añade, entre otras cosas, el tipado estático opcional, genéricos, decoradores y elementos de POO como interfaces o property accessors.

TypeScript compila código JavaScript que se ejecuta en cualquier navegador, host, sistema operativo o motor de JavaScript que admita ECMAScript 3 (o más reciente).   
https://softwarecrafters.io/typescript/typescript-tutorial-javascript-introduccion

# Comandos Básicos Typescript
https://code.visualstudio.com/docs/typescript/typescript-tutorial   

* Paso 1: Instalar TypeScript `$ npm install -g typescript `
   * Puede probar su instalación comprobando la versión.` $ tsc --version`
* Paso 2: Configurar TypeScript. TypeScript utiliza un archivo llamado `tsconfig.json` para configurar las opciones del compilador para un proyecto. IMPORTANTE!! indicar la versión de javascript `"target": "es2015"`
   * Una alternativa a crear y popular manualmente el archivo `tsconfig.json` es ejecutando el siguiente comando: (boiled plate) `$ tsc --init`   
   * Podemos generar el tsconfig.json (consultar http://typescriptlang.org / playground / TS config   
   * Podemos editar y cambiar propiedades del tsc [tsconfig.json]   
   * Podemos crear el .js según las nuevas especificaciones del tsconfig.json
   * En la documentación oficial tenemos una lista con todas las [opciones que admite el compilador](https://www.typescriptlang.org/docs/handbook/compiler-options.html).
~~~
{
  "compilerOptions": {
    "module": "commonjs",
    "esModuleInterop": true,
    "target": "es6",
    "moduleResolution": "node",
    "sourceMap": true,
    "outDir": "dist"
  },
  "lib": ["es2015"]
}
~~~
* Paso 3: Crea un archivo TS. `helloworld.ts`
* Paso 4: Verificar el compilador de TypeScript tsc se ha instalado correctamente, terminal y escribir `$ tsc helloworld.ts`. Ahora deberías ver el archivo JavaScript helloworld.js transpilado.   
Podemos compilar varios archivos: `$ tsc hello1.ts hello2.ts hello3.ts`   
También podemos compilar todos los archivos TypeScript en un solo archivo JavaScript. `$ tsc *.ts --out helloworld.js`

* Paso 5: Ejecutar la compilación de TypeScript. Podemos generar los .js con las especificaciones tsconfig.json. `$ tsc --build tsconfig.json`   
En este momento, el archivo **js** se generará automáticamente en el directorio **src**   
(se puede ejecutar desde menú tarea-ejecutar tarea, haga clic en `tsc: build-tsconfig.json`)

Si queremos evitar tener que compilar el archivo typescript cada vez que hagamos una modificación del mismo, podemos utilizar la opción --`watch`: `$ tsc *.ts --out helloworld.js --watch` o `$ tsc --watch file.js file.ts` o `$ tsc --outfile file.js file.ts`

# TypeScript extiende la sintaxis de JavaScript
TypeScript añade conceptos como clases, módulos, interfaces, genéricos y (opcionalmente) tipeo estático a JavaScript
[TypeScript Language Specification](https://github.com/Microsoft/TypeScript/blob/730f18955dc17068be33691f0fb0e0285ebbf9f5/doc/spec.md)
 
~~~
(typescript trabaja con módulos (export / import)).

file valor.ts
export interface iValores{...}
 
file a.ts
import {iValores} from "./valor"; 
~~~