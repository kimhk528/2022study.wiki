### 0. Hello World
**[Helloworld.pl]**

    use strict;    
    use warnings;

    print "Hello world";
    
**[실행]**    

    perl helloworld.pl [arg0 [arg1 [arg2 ...]]]

### 1. Variable

 -my로 선언된 모든 변수는 블록 영역 안에만 존재    
 -문자열 결합은 . 연산자    
  
    my $string = "world";
    print "Hello ".$string; # "Hello world"

-숫자연산자   

    <,  >, <=, >=, ==, !=, <=>, +, *

-문자열연산자  

    lt, gt, le, ge, eq, ne, cmp, x

-배열  

    my @array = (
    "A",
    "a",
    "b",
    )
    print $array[0]; # "A"
    print $array[1]; # "a"
    print $array[-1]; # "b"



