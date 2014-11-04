## h2. Value Objects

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

따라서, 두 번째 예제에서 두 Number 인스턴스는 동일한 정수 값을 나타내고 있지만 foo와 bar는 같지 않다.

But Value Objects offer a great place for domain logic to reside. 

하지만, 값 객체는 도메인 로직이 존재하기 위한 좋은 장소를 제공한다.

Almost every value in your application has logic associated with it, such as equality, and the best place for that logic is on an instance of a value object.

어플리케이션에서 거의 모든 값들은 그것과 관련된 로직을 지니고 있고(예, 비교 연산) 그 로직에 대한 최적의 장소는 값 객체의 인스턴스이다.


h3. Example

예제.

Consider a student grading application, where students aggregate percentage scores are used to assign letter grades and determine whether or not the student is passing or is improving.


학생의 등급 어플리케이션을 생각해보자. 여기서 학생들의 백분율 점수 집계는 문자 등급 성적을(역주. A,B,C등급을 나타냄) 할당하고 학생이 통과했는지 또는 개선 여부를 결정하는 데 사용됩니다.


`var _ = require('underscore');`
 
`var Grade = function( percentage ) {`
  `this.percentage = percentage;`
  `this.grade = this.grade( percentage ); `
`};`
 
`Grade.prototype = _.extend( Grade.prototype, {`
 
  `grades: [`
    `{ letter: 'A', minimumPercentage: 0.9, passing: true },`
    `{ letter: 'B', minimumPercentage: 0.8, passing: true },`
    `{ letter: 'C', minimumPercentage: 0.7, passing: true },`
    `{ letter: 'D', minimumPercentage: 0.6, passing: true },`
    `{ letter: 'F', minimumPercentage: 0,   passing: false }`
  `],`
 
  `passingGradeLetters: function() {`
    `return _.chain( this.grades ).where({ passing: true }).pluck('letter').value();`
  `},`
 
  `grade: function( percentage ) {`
    `return _.find( this.grades, function( grade ) { return percentage >= grade.minimumPercentage; });`
  `},`
 
  `letterGrade: function() {`
    `return this.grade.letter;`
  `},`
 
  `isPassing: function() {`
    `return this.grade.passing`
  `},`
 
  `isImprovementFrom: function( grade ) {`
    `return this.isBetterThan( grade );`
  `},`
 
  `isBetterThan: function( grade ) {`
    `return this.percentage > grade.percentage;`
  `},`
 
  `valueOf: function() {`
    `return this.percentage;`
  `}`
 
`});`
 
`module.exports = Grade;`