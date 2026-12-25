### 思路

贪心。

首先，买一个 $a$ 更大的人显然是更优的，因此以 $a$ 为第一关键字排序，从大到小枚举每个人。

然后，将所有可能自愿交朋友的人存入一个集合 $S$，假设当前考虑到 $i$ 这个人，把他存进去，然后看已经交了朋友的人，也就是 $n-|S|$ 是否大于等于 $a_i$，如果是，那么这个人确实可以免费。否则，从集合里取一个代价最小的（可能也是 $i$），然后把他买通，使得 $i$ 可以免费，这个过程可以用优先队列实现。

### 代码

```cpp
#include <bits/stdc++.h>
using namespace std;
int n, ans;
struct node {
    int a, b;
} a[1000005];
priority_queue<int, vector<int>, greater<int>> q;
bool cmp(node a, node b) {
    if (a.a == b.a)
        return a.b < b.b;

    return a.a < b.a;
}
int main() {
    cin >> n;

    for (int i = 1; i <= n; i++)
        cin >> a[i].a >> a[i].b;

    sort(a + 1, a + 1 + n, cmp);

    for (int i = n; i >= 1; i--) {
        q.push(a[i].b);

        if (a[i].a > n - q.size())
            ans += q.top(), q.pop();
    }

    cout << ans;
    return 0;
}
```
