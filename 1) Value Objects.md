h2. Value Objects

Bryan’s article describes Value Objects as “…simple objects whose equality is dependent on their value rather than an identity.” 

Bryan의 글에는 Value Object를 이렇게 묘사했다. "평등(equality)이 자신의 정체성 보다 값(value)에 의존하는 단순한 객체다."

Because JavaScript adheres to the “pass-by-reference” principle for all JavaScript objects, there are no native examples of this in ECMAScript5 or even Harmony, save for primitives. 
https://github.com/lovelyrb/7-Patterns-to-Refactor-JavaScript-Applications/wiki/_new
자바스크립트는 모든 객체에 대하여 "참조를 통한 전달"(pass-by-reference) 원칙을 준수하기 때문에, ECMAScript 5 나 Harmony(ECMAScript5 이후 버전들)에 원시 타입을 저장하는 기본 예제는 없다.

For example:
`var foo = new Number( 2 ); \n
var bar = new Number( 2 ); \n
foo === bar; // => false`
