## React 한줄 요약
컴포넌트 기반의 웹 어플리케이션 UI를 만들수 있는 JS 라이브러리로 Virtual DOM, 단방향 데이터 바인딩, JSX 문법이 특징이다.

### Virtual DOM
원래 브라우저에서는 DOM에 변화가 생기면, Render Tree를 생성하고, Layout을 만들고, Painting을 하는 과정을 다시하게 된다.  
이때 복잡한 SPA에서는 **DOM 조작이 많이 발생하므로, 웹의 성능이 저하될 수 있다.**  
이를 해결하기 위해서 **Virtual DOM을 사용**하여, 뷰에 변화가 있다면 그 변화는 실제 DOM에 적용되기 전에 **가상의 DOM에 먼저 적용**시키고, **최종적인 결과(실제 변화된 부분)만을 실제 DOM으로 전달**하여 **성능을 개선**한다.

![브라우저 Workflow](https://velopert.com/wp-content/uploads/2017/03/wvbwscn7oadykroobdd3.png)  

### 단방향 데이터 바인딩
**JS에서 HTML로만 데이터 바인딩이 가능**하다. 즉, HTML에서 변경된 내용은 데이터에 직접적으로 영향을 미칠 수 없고, **Event를 이용해서 다시 화면에 전달하는 과정이 필요**하다.  
**장점**으로 **데이터 변화에 따른 DOM 객체 갱신에 성능 저하가 발생하지 않는다.** 그리고 코드를 이해하기 쉽고, **데이터 추적과 디버깅이 용이**하다.  
**단점**은 변화를 감지하고 **화면을 업데이트하는 코드를 매번 작성해야 한다.**
![데이터 바인딩](https://i.stack.imgur.com/iz4Hs.png)

### 컴포넌트 단위 개발
컴포넌트는 UI를 구성하는 **개별적인 뷰의 단위**로 이를 통해 **개발의 생산성과 유지보수가 용이**해진다.

### JSX
JSX는 Javascript + XML로 JS의 확장 구문으로 HTML과 문법이 유사.

## Reference
- [https://velopert.com/3236](https://velopert.com/3236)
- [https://velog.io/@sunaaank/data-binding](https://velog.io/@sunaaank/data-binding)
- [https://authorkim0921.tistory.com/13](https://authorkim0921.tistory.com/13)