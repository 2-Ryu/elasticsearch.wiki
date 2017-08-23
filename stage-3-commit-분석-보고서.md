1. Add workaround for Javadoc generation issues on JDK 9 b181 



The javadoc tool on JDK 9 has issues with the combination of anonymous classes and varargs parameters.

This commit simply refactors a few anonymous classes to private inner classes.

해석 : JDK 9 b181의 Javadoc generation 문제에 대한 해결방법을 추가해라.

JDK에 있는 javadoc 툴이 익명의 class와 매개변수의 조합에 문제가 있다.
이 commit은 단순히 사설 내부 class들에 몇 개의 익명의 class에 적용되는 것이다.
= > **class의 변수 충돌 문제**

![noname01](https://user-images.githubusercontent.com/28823619/29606854-6f4cb5d4-882a-11e7-911e-8212e03bbbe4.jpg)


2.
https://github.com/elastic/elasticsearch/commit/65c353350af29228372e97471a41c42f31def887

JAVA_TOOL_OPTIONS, JAVA_OPTS가 설정되어 있는지, ES_PATH_CONF가 설정되어 있지 않은지 확인해야 한다. 

이런 변수가 정의되어 있고 사용된다면 현재 매커니즘에서는 버그가 발생한다.

그래서 우리는 변수가 정의되어 있는지를 확인하기 보다 안전한 메커니즘을 사용해야 한다.

=> if not "%JAVA_TOOL_OPTIONS%" == "" 이 구문을,
if defined JAVA_TOOL_OPTIONS 변경
,
+setlocal enableextensions 을 중간에 추가

3.   Throw exception in scroll requests using `from` (#26235) 

The `from` search parameter cannot really be used in scrolled searches. This
commit adds a check for this case to the SearchRequest#validate() method so we
can reported it as an error rather than silently ignoring it.

페이지 단위의 검색에서 "from검색변수" 는 사용되지 않는다. 따라서, scroll단위 검색에서 from변수가 발생하면 
exception을 throw한다.


116 116                validationException =  
117 117                    addValidationError("disabling [track_total_hits] is not allowed in a scroll context", validationException);  
118 118            }  
 119   +        if (source != null && source.from() > 0 &&  scroll() != null) {  
 120   +            validationException =  
 121   +                addValidationError("using [from] is not allowed in a scroll context", validationException);  
 122   +        }  
119 123            return validationException;  
120 124        }  
121 125      



