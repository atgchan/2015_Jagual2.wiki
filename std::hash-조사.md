# std::hash

+ hash 템플릿은 hash function 을 구현을 구현하는 함수 오브젝트를 정의한다. 이 함수로 인해 생성된 인스턴스는 Hash 구조를 만족한다. 조금 더 구체적으로 이야기하면, 다음을 만족하는 operator()를 정의한다.

1. Key 타입의 단일 파라미터를 받는다.
2. size_t 크기의 값을 리턴하고 이 값은 해당 파라미터에 대한 hash value 이다.
3. 호출 시 exception을 부르지 않는다.
4. 동일한 두 개의 파라미터 k1, k2에 대해서 std::hash<Key>()(k1) == std::hash<Key>()(k2)를 만족한다.
5. 서로 다른 두 개의 파라미터 k1, k2에 대해서 std::hash<Key>()(k1) == std::hash<Key>()(k2)를 만족할 확률은 매우 작다. 1.0/std::numeric_limits<size_t>::max()에 수렴한다.

+ hash 템플릿은 DefaultConstructible, CopyAssignable, Swappable, Destructible 성질을 가지고 있다.

## Notes
+ 실제의 hash function들은 독립적으로 구현되어있으며 위에서 언급한 것 외의 어떤 성질도 만족할 필요가 없다. 특히 몇 몇 구현들은 trivial hash functios들을 사용하여 integer를 그대로 맵핑한다. 다시 말하면, 에를 들어 이러한 hash functions들은 정렬되지 않은 연합 컨테이너들과 동작하지만 암호화 된 해시들처럼 동작하지는 않는다.

+ Hash functions 들은 단일 프로그램 실행에 대해서만 같은 input이 있을 때 같은 result가 나오도록 동작한다. 이러한 동작은 Dos 공격으로부터의 위험을 막아준다.

+ C string 전용은 없다. std::hash<const char*> 는 포인터의 값(메로리 주소)의 해시를 생성한다. character array를 읽어서 생성하지 않는다.

