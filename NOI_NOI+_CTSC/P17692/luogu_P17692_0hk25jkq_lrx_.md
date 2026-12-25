很好写的线性做法。

考虑初始为空序列，从大往小**插入**数。如果 $i$ 插入后上一个数为 $L$，下一个数为 $R$，那么 $i$ 的贡献为 $\min(L,R)$。

于是我们维护每个空位的权值为 $\min(L,R)$。要插入 $i$ 时，分为两种情况：

- 插入一个空位。这个空位被使用了，然后会带来两个权值为 $i$ 的空位。

- 插入到两端。此时不会使用空位，然后会带来一个权值为 $i$ 的空位。

接下来我们可以使用贪心：每次占用权值尽量大的空位。但有一种情况：如果最大的空位的权值为 $K-1$，则我们不能占用它，因为我们无法**恰好**产生 $1$ 的贡献。

我们可以感性理解它是正确的。

:::info[证明]
我们每次选择最大的一个空位，然后得到一个排列的美感 $maxans$。则大于这个值的一定无法取到。还有 $1$ 也无法取到。

我们设 $b(i)$ 表示插入 $i$ 时选择的空位的权值，如果在两端则为 $0$。设 $b_{max}(i)$ 表示取到 $maxans$ 时的 $b$ 序列。（这个序列为 $\{N-1,N-2,N-2,N-3,N-3,\dots\}$）

由于我们在轮到 $i$ 时至少会插入一个权值为 $i$ 的空位，所以最后在插入 $1$ 时，我们有 $1 \sim b_{max}(1)$ 的所有可选空位。

所以当 $K$ 从 $maxans$ 逐渐减少时，$b_1$ 会逐渐减少，直到 $2$。然后 $b_2$ 会逐渐减少，并在减少到 $b_{max}(2)-2$ 时回到 $b_{max}(2)$，同时 $b_1$ 变为 $0$。接下来一路减少到 $2$。

可以发现这个过程可以持续，直到 $K$ 为 $2$。对于所有有解的 $K$，我们可以得到解。
:::

至于实现，我们可以用一个队列维护所有空位，因为新增空位时权值时不断减少的。然后可以用 `std::list` 方便地实现插入功能。

:::success[代码]
```cpp
#include <bits/stdc++.h>

using namespace std;

using u32 = unsigned int;
using u64 = unsigned long long;

void test_case() {
    u32 N;
    u64 K;
    cin >> N >> K;
    list<u32> ans{N}; // 答案序列，初始只有一个 N，接下来会插入 N-1~1
    queue<pair<u32, list<u32>::iterator>>
        alt; // 所有空位的队列。迭代器存的是空位中后面那个元素的迭代器
    for (u32 i = N - 1; i >= 1; --i) {
        while (!alt.empty() &&
               (alt.front().first > K || alt.front().first + 1 == K)) {
            alt.pop();
        }
        if (!alt.empty()) {
            K -= alt.front().first;
            list<u32>::iterator nex = alt.front().second;
            alt.pop();
            list<u32>::iterator it = ans.insert(nex, i);
            alt.emplace(i, it);
            alt.emplace(i, nex);
        } else {
            // 插入到最前面
            alt.emplace(i, ans.begin());
            ans.push_front(i);
        }
    }
    if (K) {
        cout << "-1\n";
    } else {
        for (u32 i : ans) {
            cout << i << ' ';
        }
        cout << '\n';
    }
}
int main() {
    cin.tie(nullptr)->sync_with_stdio(false);
    u32 t, c;
    cin >> t >> c;
    while (t--) {
        test_case();
    }
}
```
:::
