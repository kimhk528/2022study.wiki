* 개별코드의 예상 작동 확인 활동
* 모듈, 함수단위

### Python
 **unittest**
>* Test Fixture:  Test를 수행할 때 사전에 필요한 준비와 그와 관련된 동작을 실행
>* Test Case: 테스트의 개발 단위. 함수의 리턴 값을 확인하거나, 변수 값을 확인 
>* Test Suite:  Test Case의 집합.  한 번에 같이 실행해야 할 테스트들을 종합한 결과
>* Test Runner:  실제 Test case를 실행, 테스트 결과를 사용자에 제공
     
* https://wikidocs.net/16107
* https://kibua20.tistory.com/226
* https://docs.python.org/3/library/unittest.html
  
       
      
### Perl

     use Test::More "no_plan";
     use Horse;    
    
     my $trigger = Horse->named("Trigger");   
     isa_ok($trigger, "Horse");   
    
    =>ok 1 - The object isa Horse
  
* https://docstore.mik.ua/orelly/perl4/porm/ch14_03.htm

      
### JavaScript

**Qunit**  
<test.html>    
    
     <!DOCTYPE html>
     <html>
     <head>
       <meta charset="utf-8">
       <meta name="viewport" content="width=device-width">
       <title>QUnit Example</title>
       <link rel="stylesheet" href="https://code.jquery.com/qunit/qunit-2.6.0.css">
     </head>
     <body>
       <div id="qunit"></div>
       <div id="qunit-fixture"></div>
       <script src="https://code.jquery.com/qunit/qunit-2.6.0.js"></script>
       <script src="test.js"></script>
     </body>
     </html>

<test.js>    
    
     const l=new LinkedList();
     l.append("kim");
     l.append("hyung");
     l.append("keun");
     l.append("!!!");
     QUnit.test("linkedlist test", function (assert) {
         assert.deepEqual(l.select(3), "keun", "pass");
         assert.deepEqual(l.search("!!!"), 4, "pass");   
         assert.ok(l.search("kim")==1, "pass");
       });

* https://minwook-shin.github.io/qunit/
