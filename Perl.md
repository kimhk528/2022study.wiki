https://qntm.org/perl_kr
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
    print (scalar @array); #3
    print $#array; #2

### 2. 조건문  

    if($strlen >= 15) {
        print "'", $word, "' is a very long word";
    } elsif(10 <= $strlen && $strlen < 15) {
        print "'", $word, "' is a medium-length word";
    } else {
        print "'", $word, "' is a a short word";
    }

    ($lost == 1 ? "oo" : "ee")

### 3.반복문   

    my $i = 0;
    while($i < scalar @array) {
        print $i, ": ", $array[$i];
        $i++;
    }
  

    for(my $i = 0; $i < scalar @array; $i++) {
        print $i, ": ", $array[$i];
    }


