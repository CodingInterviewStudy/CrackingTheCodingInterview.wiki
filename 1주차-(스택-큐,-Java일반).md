## 스택과 큐

### 스택

- First In Last Out
- 재귀 백트랙에서 작업수행시, 재귀를 반복으로 바꿀 때

```java
Stack<Integer> s = new Stack<>();
//Stack은 Vector로 구현, 원시값을 넣어도 래퍼클래스로 변환
//s.push(Integer.valueOf(1)) 이렇게 안써도됨
s.push(1); 
s.push(2)
s.pop(); //2
```

### 큐

- First In First Out
- 너비우선탐색, 캐시를 구현할 때

```java
Queue<Integer> q = new LinkedList<>();
q.add(1);
q.remove(2);
q.remove(); //1
```

## 자바

### 오버로딩, 오버라이딩

- 오버로딩(overloading) : 두 메서드가 같은 이름을 갖고 있으나 인자의 수나 자료형이 다른 경우

- 오버라이딩(overriding) : 상위 클래스의 메서드와 이름/용례가 같은 함수를 하위 클래스에서 재정의하는 것

  > 용례(signature) : 메서드 이름과 매개변수 목록의 조합

### 컬렉션 프레임워크

![img](http://blog.breakingthat.com/wp-content/uploads/2018/05/java_collection_3.jpg)

- **Collection** 프레임워크는 객체 여러 개를 저장하고 다루는 데 사용
- **Collections**는 Collection 객체를 다루는 여러 유용한 메서드를 제공
- 그래서 HashMap의 정렬은 : Collection 인터페이스를 구현한 ArrayList의 경우 Collections.sort()로 정렬하고, Map은 entrySet 등으로 Collection 객체화해서 Collections.sort() 메서드를 사용.

#### ArrayList

동적으로 크기가 조절되는 배열. 새 원소를 삽입하면 크기가 늘어난다.

```java
ArrayList myArr = new ArrayList();
myArr.add("one");
myArr.add("two");
System.out.println(myArr.get(0));
```

#### Vector

ArrayList와 비슷하지만 동기화되어 있다.

```java
Vector myVect = new Vector();
myVect.add("one");
myVect.add("two");
System.out.println(myVect.get(0));
```

#### LinkedList

순환자를 어떻게 사용하는지 알아두자.

```java
LinkedList myLinkedList = new LinkedList();
myLinkedList.add("two");
myLinkedList.addFirst("one");
Iterator iter = myLinkedList.iterator();
while(iter.hasNext()){
	System.out.println(iter.next());
}
```

#### HashMap

```java
HashMap map = new HashMap();
map.put("one", "uno");
map.put("two", "dos");
System.out.println(map.get("one"));
```



![img](https://t1.daumcdn.net/cfile/tistory/175466144CC11C2755)

- **List, Set, Map의 차이**

  - **List**
    - 데이터를 순차적으로 저장한다.
    - 데이터의 중복을 허용한다. 
    - 데이터로 null을 허용한다.
  - **Set**
    - 순서없이 Key로만 데이터를 저장한다.
    - Key의 중복을 허용하지 않는다.
    - Key로 null을 허용하지 않는다.
  - **Map**
    - 순서없이 Key, Value로 데이터를 저장한다.
    - Value는 중복을 허용하지만 Key의 중복을 허용하지 않는다.
    - Key로 null을 허용하지 않는다.

- **HashMap/TreeMap/LinkedHashMap**

  - **HashMap**: 검색과 삽입에 O(1), 키의 순서는 무작위, 연결리스트로 이루어진 배열로 구현

  - **TreeMap**: 검색과 삽입에 O(logN), 키는 정렬되어 있음(키는 Comparable 인터페이스를 구현하고 있어야 함), [레드-블랙 트리](https://velog.io/@main_door/레드블랙트리)로 구현

  - **LinkedHashMap**: 검색과 삽입에 O(1), 키는 삽입한 순서대로 정렬, 양방향 연결 버킷(double-linked bucket)으로 구현

    > 양방향 연결버킷: 버킷이 이중연결리스트와 같이 서로 참조할 수 있는 구조라는 뜻으로 이해함

### 접근 제한자

- **public** : 접근에 제한없음
- **protected** : 같은 패키지 안이나 파생클래스에서만 접근가능
- **default** : 같은 패키지 안에서만 접근가능
- **private** : 자기자신 클래스 안에서만 접근가능
- 그래서 기본 생성자를 private으로 선언하면 : A클래스의 내부클래스B 또는 A를 내부클래스로 가지는 상위클래스Q에서만 해당 생성자를 호출할 수 있음. 또한, A클래스는 자기자신 또는 부모의 내부클래스에서만 상속할 수 있음. 왜냐하면 A클래스를 자식 클래스로 인스턴스화할 때 부모 클래스의 기본 생성자를 자동으로 호출해야하기 때문. 

### 생성자

- new 연산자로 생성자를 실행하면 힙 영역에 객체를 생성하고 객체주소를 리턴한다

- 모든 클래스는 생성자가 반드시 존재하며, 없을 경우 컴파일러가 기본 생성자를 만듦

- 자식 클래스의 생성자는 부모 클래스의 기본 생성자(매개인자가 없는)를 호출한다

- 부모 클래스의 생성자가 모두 매개인자를 가진다면, 자식 생성자는 super 키워드로 부모 생성자를 호출할 수 있다

  ```java
  Car(){
  	Car(String s){}
      
  	class SubCar extends Car{
  		SubCar(){
  			/* super 키워드는 생성자의 가장 첫 줄에 와야 한다 */
  			// super();
  			/* 매개인자를 넘길 수도 있다 */
  			super("Morning");
  		}
  	}
  }
  ```

- 생성자간 코드 중복을 피하기 위해 다른 생성자를 호출할 수 있다

  ```java
  Car(){
  }
  Car(String model){
  	this(model, 0);
  }
  Car(String model, int maxSpeed){
  	this.model = model;
  	this.maxSpeed = maxSpeed;
  }
  ```

- 생성자를 이용해 인스턴스를 복사할 수 있다.

  ```java
  Car(Car c){
  	model = c.model;
  	maxSpeed = c.maxSpeed;
  }
  ```

### try-catch-finally

try블록은 종료되는 순간 finally문을 실행한다. 실행도중 가상머신이 종료되거나 스레드가 죽어버리지 않는이상 return, continue, break, exception 등 try문을 벗어나려 해도 무조건 finally문이 실행된다. 

### final, finally, finalize

- **final**: 변수나 메서드 또는 클래스가 변경불가능하도록 바뀐다. 다시말해 원시변수는 상수가 되고, 참조변수는 다른 객체를 가리킬 수 없으며, 메서드는 오버라이드 할 수 없으며 클래스는 상속할 수 없다.
- **finally**: try/catch 블록이 종료될 때 항상 실행될 코드를 정의하는 구문이다.
- **finalize**: 가비지 콜렉터(gc)가 더이상 참조가 존재하지 않는 객체를 메모리에서 삭제하겠다고 결정하는 순간 호출된다.

### 자바 제네릭과 C++템플릿의 차이

JavaClass<String>과 JavaClass<Integer>는 정적 멤버변수를 공유하지만, CppClass<String>과 CppClass<int>는 공유하지 않는다. 왜냐하면 자바컴파일러는 소스코드를 바이트코드로 변환할 때 타입을 제거하고 넘기는 데 반해, C++컴파일러는 템플릿에 따라 각각 타입에 대한 템플릿 코드를 생성하기 때문이다. 

## 추가자료

- [프로그래머스 코딩테스트연습 - 스택/큐 (programmers.co.kr)](https://programmers.co.kr/learn/courses/30/parts/12081)

- [오늘부터 전공면접 IT - 스택/큐 객관식 문제풀이(hexoul.github.io)](https://hexoul.github.io/prepare-interview-data/ds/2)

- **Java일반 면접질문 모음**

  - [[기술면접\] CS 기술면접 질문 - 개발 언어 (7/8) - MangKyu's Diary (tistory.com)](https://mangkyu.tistory.com/94)

  - [[기술 면접 질문\] 기술 면접 예상 질문 대비하기 - Java편 - Heee's Development Blog (gmlwjd9405.github.io)](https://gmlwjd9405.github.io/2017/10/01/basic-concepts-of-development-java.html)

  - [신입개발자 기술면접 #1 - Java 질문 모음 (tistory.com)](https://sas-study.tistory.com/53)

- **Java Collection프레임워크 정리/비교**

  - [JAVA Collection과 Map에 대해서 (tistory.com)](https://withwani.tistory.com/150) : 각 자료구조 특징 및 사용법

  - [Collection Archives - 조금 늦은, IT 관습 넘기 (JS.Kim) (breakingthat.com)](http://blog.breakingthat.com/category/java/collection/) : 자료구조별 성능, 특징비교

  - [[Java\] Java Collection 구조 정리 (tistory.com)](https://bangu4.tistory.com/194) : 위 두 글에서 다루는 주제를 간략하게 소개하는 글