console.log("Hello World");  
    
**//배열**  
var arr=['a','b','c','d'];  
console.log(arr[1]);  
arr[2]=3;  
console.log(arr);  
console.log(arr.length);  
arr.push('E'); //값추가  
console.log(arr);  
    
**//반복문**  
var number=[1,33,569,12,2498];  
var i=0;  
var total=0;  
while(i<number.length){  
    total+=number[i];  
    console.log(total);  
    i+=1;  
}  
console.log(`total,${total}`);  
    
**//함수**  
function sum(first,second){  
    return first+second;  
}  
console.log(sum(2,4));  
    
**//배열vs객체**  
var members=['adsfb','d382','hoya'];  
console.log(members[1]); //d382  
var i=0;  
while(i<members.length){  
    console.log('array loop',members[i]);  
    i+=1;  
}  
var roles={  
    'programmer':'adsfb',  
    'designer':'d382',  
    'manager' :'hoya'  
}  
console.log(roles.designer); //d382  
for( var name in roles){  
    console.log(name, roles[name]);  
}  
/*객체 데이터 처리*/  
var o={  
    v1:'v1',  
    v2:'v2',  
    f1:function f1(){  
        console.log(this.v1);  
    },  
    f2:function f2(){  
        console.log(this.v2);  
    }  
}  
o.f1();  
o.f2();  
     
** //모듈화 **  
/**  
//1.모듈로직하단  
module.exports=o;   
//2.사용로직선언  
var part=require('./mpart.js');  
part.f();  
*/  