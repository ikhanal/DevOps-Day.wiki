How to check current version of typescript:
Windwos: Power Shell and type `tsc-v`
E.g. `PS C:\Users\ishwo\Documents\Projects\mySaasProject\myproject\aspnet-core-angular\angular> tsc-v`
`Version 1.0.3.0`



***

ERROR in The Angular Compiler requires TypeScript >=3.1.1 and <3.2.0 but 3.2.1 was found instead.

To fix this install the specific typescript version 3.1.6

`npm i typescript@3.1.6 --save-dev --save-exact`