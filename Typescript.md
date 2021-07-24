# COMANDOS BÁSICOS TYPESCRIPT
* Paso 1: Instalar TypeScript `$ npm install -g typescript `
* Paso 2: Configurar TypeScript. TypeScript utiliza un archivo llamado `tsconfig.json` para configurar las opciones del compilador para un proyecto. 
   * Generar el tsconfig.json (boiled plate) `$ tsc --init`   
   * Podemos generar el tsconfig.json (consultar http://typescriptlang.org / playground / TS config   
   * Podemos editar y cambiar propiedades del tsc [tsconfig.json]   
   * Podemos crear el .js según las nuevas especificaciones del tsconfig.json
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
* Podemos generar los .js con las especificaciones tsconfig.json. `$ tsc --build tsconfig.json` 

   
 (podemos usar --watch) `$ tsc --watch file.js file.ts or tsc --outfile file.js file.ts`
~~~
(typescript trabaja con módulos (export / import)).

file valor.ts
export interface iValores{...}
 
file a.ts
import {iValores} from "./valor"; 
~~~