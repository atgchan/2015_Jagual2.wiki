# std::hash

+ hash 템플릿은 hash function 을 구현을 구현하는 함수 오브젝트를 정의한다. 이 함수로 인해 생성된 인스턴스는 Hash 구조를 만족한다. 조금 더 구체적으로 이야기하면, 다음을 만족하는 operator()를 정의한다.

1. Key 타입의 단일 파라미터를 받는다.
2. size_t 크기의 값을 리턴하고 이 값은 해당 파라미터에 대한 hash value 이다.
3. 호출 시 exception을 부르지 않는다.
4. 동일한 두 개의 파라미터 k1, k2에 대해서 std::hash<Key>()(k1) == std::hash<Key>()(k2)를 만족한다.
5. 서로 다른 두 개의 파라미터 k1, k2에 대해서 std::hash<Key>()(k1) == std::hash<Key>()(k2)를 만족할 확률은 매우 작다. 1.0/std::numeric_limits<size_t>::max()에 수렴한다.

