Welcome to the 7-Patterns-to-Refactor-JavaScript-Applications wiki!

url : http://journal.crushlovely.com/post/88286828068/7-patterns-to-refactor-javascript-applications-value

***

On October 17, 2012, Bryan Helmkamp, founder of Code Climate, wrote a blog post outlining 7 patterns to refactor fat ActiveRecord models in Ruby on Rails. 

2012년 10월 17일, Bryan Helmkamp, Code Climate 설립자가 루비온 레이즐의 액티브 레코드 모델들(대표적인 객체 레이어들)을 리팩토링할 7개의 패턴을 요약하여 블로그 포스트를 작성했다.

Here at Crush & Lovely, this post is a core reference for all Rails developers on how to separate concerns, write modular, concise and expressive code, and make testing exceedingly simple.

여기 'Crush & Lovely'의 포스트는 모든 Rails개발자를 위해 어떻게 문제를 분리하고, 모듈 형으로 작성하며, 간결하면서도 표현적인 코드를 만들고, 매우 간단한 테스트를 만드는 지에 대한 핵심 레퍼런스이다. 

This series of posts demonstrates these concepts in the JavaScript environment; they are no less applicable to data models in JavaScript, and are equally as valuable. 

이 시리즈의 포스트에서는 자바스크립트 환경에서 이러한 개념들을 보여준다 : 자바스크립트의 데이터 모델보다 더 적합하거나 거기에 필적할 만한 가치 있는 것도 없다.

Each week, one of the seven patterns will be explained. This week, we’ll be talking about Value Objects.

매주, 일곱 패턴 중 하나를 설명한다. 이번 주는 Value Object에 대해 이야기할 것이다.

[Patterns]
* Value Objects
* Service Objects
* Form Objects
* Query Objects
* View Objects
* Policy Objects
* Decorators