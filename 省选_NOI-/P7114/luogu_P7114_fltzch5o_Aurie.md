## 思路

提供一种非常简单的 $O(n\log{n}+26n)$ 的做法！

这题中 $C$ 是特殊的，因此考虑枚举后缀作为 $C$，此时需要算出去掉 $C$ 后的前缀 $S$ 能够拆成多少种 $AB$，记 $S$ 的最小循环节长度为 $len$（可以用 KMP 求出任意前缀的最小循环节）。

* 若 $|S|\bmod len \not= 0$ 或 $|S|=len$ 则 $S$ 只能自己单独构成一个循环节，此时需要求出有多少个 $S$ 的前缀 $S'$ 满足 $\operatorname{F}(S')\le \operatorname{F}(C)$。这个可以 $O(26n)$ 预处理出来，$O(1)$ 查询（具体方法见下文）。

* 否则枚举 $|S|$ 的因数 $d$，统计 $|A|+|B|=d$ 的方案数，可以发现答案即为有多少个原串的前缀，满足其长度小于 $d$ 且 $\operatorname{F}$ 值小于等于 $\operatorname{F}(C)$，发现和上文那个是一个东西，直接使用预处理出来的结果就行了。

## 复杂度

总复杂度：$O(26n+n\log{n})$，预处理为 $O(26n)$，$1\sim n$ 所有数的因数个数之和是 $O(n\log{n})$ 级别的，这个是数论题的常见结论，考虑预处理因数的时候可以用如下伪代码：

```
for (i = 1; i <= n; i++):
    for (j = i; j <= n; j += i):
        d[j].insert(i);
```

即枚举因数，再枚举因数的倍数，找到因数属于谁。这份伪代码是调和级数级别的，调和级数是 $O(n\log{n})$，所以 $1\sim n$ 所有数的因数个数是 $O(n\log{n})$ 级别的。

## 预处理

可以对于每一个前缀算出其 $\operatorname{F}$ 值，考虑一个查询会查到它当且仅当查询的 $\operatorname{F}$ 值大于它且查询的下标大于它的长度，乍一看是个二维数点问题（我刚开始就水灵灵的离线，开始二维数点，然后被卡常卡爆）但其实可以开 $26$ 个 $O(n)$ 的数组然后利用前缀和、差分直接把所有点的答案预处理出来就行了。

## 代码

实现的不好可能会被卡常。有方法避免，不过在此之前插一句题外话：

非常巧，我和另一位素不相识的大神同一天做这道题，然后想到同一种做法，然后发现题解区没有，然后决定申请添加该做法，甚至还在讨论区相遇了。

他使用了更好的管理因数的方法从而避免被卡常，我使用手写链表管理（用 `vector` 管理必被卡飞）。他的方法比我的更 Cache-Friendly 因此在遍历因数时能够卡进 CPU L2 缓存从而跑的飞快，我用的链表显然是 Cache-VeryUnfriendly，比 `vector` 快纯属静态数组常数小。

我的最终解决方法：考虑到随机数据这个做法应该跑不满且跑的飞快，那能被卡肯定是因为出题人特殊构造了数据，但是既然特殊构造的数据肯定有其特殊性质，例如有一串非常长的且每个字符都相同的前缀，那不妨把这种性质当作特殊性质去做、去优化，最终能够做到随机数据跑的飞快，特殊数据特殊优化！

具体优化详见代码，当然你也可以把两种优化结合起来写。

::::info[代码]

```cpp

#include <bits/stdc++.h>
using namespace std;
constexpr int N = (1 << 20) + 10, V = (1 << 20);
int hd[N], nxtt[14698352], val[14698352], mk[26], bl0[N], bl1[N];
string s;
int pre[27][N];
void solve() {
    cin >> s;
    const int n = s.length();
    s = ' ' + s;
    vector<int> nxt(s.length());
    for (int i = 2, j = 0; i <= n; i++) {
        while (j && s[j + 1] != s[i]) j = nxt[j];
        if (s[j + 1] == s[i]) j++;
        nxt[i] = j;
    }
    for (int i = 1; i <= n; i++) s[i] -= 'a';
    int flag = n;
    for (int i = 1; i < n; i++) {
        if (s[i] != s[i + 1]) {
            flag = i; // 找到每个字符都相同的前缀的长度。
            break;
        }
    }
    if (flag == n) {
        long long ans = 0;
        for (int i = 2; i < n; i++) {
            if ((n - i) & 1) ans += bl1[i];
            else ans += bl0[i];
        }
        cout << ans << '\n';
        return;
    }
    memset(mk, 0, sizeof mk);
    for (int i = 0; i < 27; i++) for (int j = 1; j <= n; j++) pre[i][j] = 0;
    int cnt = 0;
    for (int i = 1; i <= n; i++) {
        if (((++mk[(int) s[i]]) & 1) == 1) cnt++;
        else cnt--;
        pre[cnt][i]++;
    }
    for (int i = 0; i < 27; i++)
        for (int j = 1; j <= n; j++) pre[i][j] += pre[i][j - 1];
    for (int i = 1; i < 27; i++)
        for (int j = 1; j <= n; j++) pre[i][j] += pre[i - 1][j];
    memset(mk, 0, sizeof mk);
    cnt = 0;
    long long ans = 0;
    for (int i = n; i > 1; i--) {
        if (((++mk[(int) s[i]]) & 1) == 1) cnt++;
        else cnt--;
        if (i <= flag + 1) { // 如果前面的都相同则可以 O(1) 查出答案。
            if (cnt) ans += bl1[i - 1];
            else ans += bl0[i - 1];
            continue;
        }
        const int p = i - 1;
        const int len = p - nxt[p];
        if (p % len != 0 || len == p) {
            ans += pre[cnt][p - 1];
        } else {
            for (int j = hd[p]; j; j = nxtt[j])
                if (val[j] % len == 0) ans += pre[cnt][val[j] - 1];
        }
    }
    cout << ans << '\n';
}
int idx;
int main() {
    ios::sync_with_stdio(0); cin.tie(0);
    for (int i = 1; i <= V; i++)
        for (int j = i; j <= V; j += i)
            bl1[j] += i - 1, // 针对特殊性质做预处理。
            bl0[j] += (i - 1) >> 1,
            val[++idx] = i, // 预处理因数并用链表存储。
            nxtt[idx] = hd[j],
            hd[j] = idx;
    int t;
    cin >> t;
    while (t--) solve();
    return 0;
}

```

::::
