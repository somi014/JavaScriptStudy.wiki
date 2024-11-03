


7.8 typeof연산자
typeof 연산자로nuLL값을연산해보면"nuLL"이 아닌"object"를반환한다는데주의하자.
따라서값이nuLL타입인지확인할때는typeof 연산자를사용하지말고일치연산자(==)를사용하자. 
var foo = null;
typeof foo === null; // -false
foo === null;        //- true
선언하지 않은 식별자를 typeof 연산자로 연산해 보면 ReferenceError가 발생하지 않고 undefined를 반환한다
