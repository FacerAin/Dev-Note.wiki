## One Hot Encoding
**단어 집합의 크기를 벡터의 차원**으로 하고, **표현하고 싶은 단어의 인덱스에 1을 부여**하고, **다른 인덱스들에는 0을 부여**하는 방식
![https://miro.medium.com/max/1400/1*ggtP4a5YaRx6l09KQaYOnw.png](https://miro.medium.com/max/1400/1*ggtP4a5YaRx6l09KQaYOnw.png)

## 특징
간편하게 구현할 수 있지만, 단어의 개수가 많아질 수록 **차원의 크기가 매우 커진다는 단점**이 있다. (희소 벡터, 차원의 저주)  
또한 단어 벡터가 **단어의 의미를 내포하고 있지 않다.**
- [https://www.google.com/url?sa=i&url=https%3A%2F%2Ftowardsdatascience.com%2Fbuilding-a-one-hot-encoding-layer-with-tensorflow-f907d686bf39&psig=AOvVaw2Q151ER6hxCfmhbAei_RPj&ust=1637156240463000&source=images&cd=vfe&ved=0CAgQjRxqFwoTCLjQprOAnfQCFQAAAAAdAAAAABAD](https://www.google.com/url?sa=i&url=https%3A%2F%2Ftowardsdatascience.com%2Fbuilding-a-one-hot-encoding-layer-with-tensorflow-f907d686bf39&psig=AOvVaw2Q151ER6hxCfmhbAei_RPj&ust=1637156240463000&source=images&cd=vfe&ved=0CAgQjRxqFwoTCLjQprOAnfQCFQAAAAAdAAAAABAD)