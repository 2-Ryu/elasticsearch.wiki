1. Add workaround for Javadoc generation issues on JDK 9 b181 

(ywelsch committed **8 hours ago**)

The javadoc tool on JDK 9 has issues with the combination of anonymous classes and varargs parameters.

This commit simply refactors a few anonymous classes to private inner classes.

해석 : JDK 9 b181의 Javadoc generation 문제에 대한 해결방법을 추가해라.

JDK에 있는 javadoc 툴이 익명의 class와 매개변수의 조합에 문제가 있다.
이 commit은 단순히 사설 내부 class들에 몇 개의 익명의 class에 적용되는 것이다.
= > **class의 변수 충돌 문제**