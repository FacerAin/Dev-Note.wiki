## TF-IDF(Term Frequency-Inverse Document Frequency) 한줄 요약
TF-IDF는 출현 빈도를 사용하여 어떤 단어 x가 문서 y 내에서 **얼마나 중요한지** 나타내는 수치
![TF-IDF](https://miro.medium.com/max/1200/1*qQgnyPLDIkUmeZKN2_ZWbQ.png)

### TF
특정 문서 y에서 특정 단어 x의 등장 횟수.

### df
특정 단어 x가 등장한 문서 수

### idf
df에 반비례하는 수  
모든 문서에서 자주 등장하는 단어들(Ex The, A)은 중요도가 낮다는 것을 반영    
**log를 취해주는 이유**는 문서의 개수 n이 커질 수록 **idf 값이 기하급수적으로 커지는 것을 막기 위함**  
또한 **1을 더해주는 이유는** idf 값이 0이 되는 것을 방지함.  



## Reference
- 김기현의 자연어 처리 딥러닝 캠프 (김기현)
- [https://wikidocs.net/31698](https://wikidocs.net/31698)
- [https://towardsdatascience.com/tf-term-frequency-idf-inverse-document-frequency-from-scratch-in-python-6c2b61b78558](https://towardsdatascience.com/tf-term-frequency-idf-inverse-document-frequency-from-scratch-in-python-6c2b61b78558)