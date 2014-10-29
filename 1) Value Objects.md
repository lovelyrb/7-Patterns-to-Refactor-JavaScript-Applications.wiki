h2. Value Objects

Bryan’s article describes Value Objects as “…simple objects whose equality is dependent on their value rather than an identity.” 

Bryan의 글에는 Value Object를 이렇게 묘사했다. "비교시 자신의 상태보다 값(value)을 우선하는 단순한 객체다."

Because JavaScript adheres to the “pass-by-reference” principle for all JavaScript objects, there are no native examples of this in ECMAScript5 or even Harmony, save for primitives. 

자바스크립트는 모든 객체에 대하여 "참조를 통한 전달"(pass-by-reference) 원칙을 준수하기 때문에, ECMAScript 5 나 Harmony(ECMAScript5 이후 버전들)에 원시 타입을 저장하는 기본 예제는 없다.

For example:

`var foo = new Number( 2 );`

`var bar = new Number( 2 );`

`foo === bar; // => false`


The first example assigns primitive integers to the variables foo and bar, which are equal by their value, even though primitives are technically still objects in JavaScript. 

첫 번째 예제에서는 원시 타입 정수를 변수 foo와 bar에 바로 할당했다, 비록 이들의 값은 같을지라도 원시 요소들은 기술적으로 여전히 자바스크립트의 객체임을 알 수 있다. (역자. java와 같은 언어에는 new Integer(2);와 같은 것은 원시 타입임으로 true로 평가된다. 하지만 자바스크립트는 foo와 bar 각각이 다른 객체임으로 false다.)


The Number constructor, even though it provides a wrapper for primitives, is a Plain Old JavaScript Object, and is therefore equal by reference, not value. 

정수 생성자가 원시 타입의 래퍼를 제공할지라도, 값이 아닌 참조에 의해 비교 연산을 하는 그저 평범하고 구식의 자바스크립트 객체일 뿐이다. 

Thus, in the second example, foo does not equal bar, even though both Number instances represent the same integer value.

따라서, 두 번째 예제에서는 foo와 bar는 
