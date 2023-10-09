# Introducción

> Esto puede ir cambiando porque el lenguaje está en desarrollo y en evolución; recién está en sus primeras etapas como lenguaje y es solo un lenguaje de juguete más.

Ignis es un lenguaje de programación de propósito general, con tipado estático y fuerte, e inmutabilidad por defecto en variables. Lenguajes que inspiraron Ignis son Typescript y Rust. Cuenta con Garbage Collector para la gestión de memoria de clases y reglas de ownership y borrowing, similares a Rust.
El objetivo de Ignis no es ser utilizado por todo el mundo, sino ser un lenguaje para que yo aprenda cómo se hace y funciona un lenguaje de programación. Y si de paso lo puedo usar para hacer scripts para reemplazar el código escrito en Bash u otros lenguajes, especialmente Lua y Python (odio Lua).

## Objetivos del lenguaje

El principal objetivo es ser un lenguaje parecido a TypeScript, sin los aspectos negativos de TypeScript, transpilar a JavaScript, y evitar los problemas que ello conlleva. Y con características de Rust, como la inmutabilidad de las variables, el tipado estático y el ownership y borrowing de variables y funciones.

También tendrá un Garbage Collector pequeño para la gestión de la memoria de clases y estructuras de datos, pero con reglas de ownership de variables como en Rust. La idea de hacer esto un punto medio entre las dos ideas es no tener la penalización de un GC enorme y no tener los problemas de lifetime que hay en Rust con las estructuras, es decir, funcionar lo mejor de los dos mundos.

También transpilará a Lua (odio Lua), para no tener que usar Lua directamente nunca más. Existen alternativas para Lua que transpilan a Lua con tipado estático, pero ninguna me gusta.

```typescript
import { println } from "std:io";

function main(): void {
  println("Hello World");
}
```

El lenguaje principalmente iba a ser compilado a binario por defecto, pero con la opción de ser interpretado para reemplazar scripts en Bash o Python. Pero lo primero aún no está por ser algo muy complejo y ciertos problemas con LLVM. Esto sigue en pie como una opción, pero ahora por practicidad se va a ir por un ByteCode y una máquina virtual.

### Objetivos

#### Tener una sintaxis estilo TypeScript

Ya la tiene; es una de las primeras cosas que se implementó. Faltan características como las clases, enums, template literal, arrow functions, etc. Poco a poco.

#### Compilado

Como dije, por limitaciones técnicas de momento no es compilado.

#### Tipado estático y estricto

Esta es una de las mejores características del lenguaje. Nunca más tener que aguantar que un objeto devuelva `undefined` porque su propiedad no existe o que se sume un número y un string porque no sabes qué te está llegando como parámetro de una función.

#### Posibilidad de transpilado a Lua

La idea de esto es que el lenguaje se pueda transpilar a Lua con el objetivo de configurar NeoVim. El objetivo sería tener una librería de Ignis con la firma de la API de NeoVim y facilidad para agregar las APIs de los plugins que se elijan.

#### Compatibilidad con scripting

No quiero que sea la función principal, pero tal vez con el ByteCode se pueda saltar esta restricción. Mi objetivo con esto es reemplazar scripts que tengo en mi sistema por código en Ignis.

#### Librería Estándar

Obviamente, un lenguaje que se precie tiene que tener una buena librería estándar. Cosas que quiero que tenga esta librería:

##### Una buena librería HTTP

No puede ser que un backend developer tenga una librería mala HTTP. Mi objetivo es que se pueda hacer un backend 100% funcional con la librería estándar.

##### Librería de Test

Estilo la librería que viene incluida con Rust.

##### Librería CLI

Para facilitarme la vida a la hora de hacer scripts y comandos. Estilo clip de Rust pero integrado en la librería estándar.

##### IO

No hay lenguaje serio que no tenga entrada y salida estándar.

##### Gestión de Memoria

Principalmente para poder reimplementar el GC en Ignis sin problemas.

##### Env

Para acompañar a la librería HTTP.

##### Regex

Una librería de Regex.

##### Math

Funciones y constantes para hacer matemáticas en Ignis.

##### Time

Esto me gustaría hacer un énfasis importante y correcto, para no tener un `Date` de JavaScript y no se tenga que depender de una librería externa.

##### Primitivos

La principal idea de los primitivos no es los primitivos en sí, sino los métodos asociados a ellos, como puede ser un `.toString()` en todos los tipos de datos, o un conversor de `string` a `int` por ejemplo. Cosas necesarias para poder trabajar en un lenguaje de programación con tipado estático y estricto.

#### "Package" Manager

No es algo que sí o sí tiene que estar, pero sería bueno que se creen librerías o programas en Ignis y que se puedan bajar e instalar o agregar a un proyecto. Más o menos como sería Cargo en Rust o NPM para Node. No tengo grandes aspiraciones, no creo tener un repositorio central donde se descarguen las cosas, simplemente que se descarguen desde GitHub o un repositorio git sirve.
