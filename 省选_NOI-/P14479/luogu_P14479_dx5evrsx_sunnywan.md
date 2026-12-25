~~将题面错看成每次贡献是匹配位置的数量，然后深度思考 1h 并认为题目不可做。~~ $\leftarrow$ 这个可做吗？

交了暴力发现题目读错了，只要存在一样的位置就贡献 1（唉）。

### 怎么想到的

只有一次询问怎么做？假设一次询问区间 $[1,n]$，感觉到过程是每次扩展到某个前缀，那么好像需要弄出每个 $[1,i],[i+1,2i]$ 匹配是否有贡献，记到 $c_i$，然后可以有办法 DP 出扩展到每个签注的答案，比如 $f_i=\max_{j\le\frac{i}{2}}(f_j+c_j)$。

每次扩展的长度翻倍诶，这里的转移是偏序 $j\le\frac{i}{2}$，所以 $i$ 变大肯定会更好，于是我们可以倒过来看这个 DP，每次找到最大的有贡献的扩展位置。

![](https://cdn.luogu.com.cn/upload/image_hosting/5ky46hxw.png)

什么样的扩展位置能有贡献？如上图，那么找到那个匹配的字符，它出现在 $x_1,x_2$，那扩展位置 $[1,p],[p+1,2p]$ 需要满足 $p=x_2-x_1$ 和 $2p\le n$。

所以我们枚举每个字符，尝试找到 “如果它和后面一次出现位置匹配了” 扩展位置最远可以在哪里。从大到小枚举 $x_1$，然后找到它最后一个出现位置 $x_2$，如果 $(p=x_2-x_1)>n/2$ 说明 $x_2$ 无法匹配到 $x_1$，自然也无法匹配到更靠前的出现位置，就可以把它删掉了。根据这个单调性，每种数开一个栈就好。

每次递归长度减半，所以时间空间好像都是 $O(n)$。总时间复杂度 $O(qn)$。

```cpp
#include <bits/stdc++.h>
using namespace std;
using u32 = unsigned;
using i64 = long long;
using u64 = unsigned long long;

constexpr int N = 1000005;
int n, q, a[N];

int top[N], nxt[N], id, val[N];
inline void push(int u, int v) { nxt[++id] = top[u], val[id] = v, top[u] = id; }

int dfs(int l, int r) {
  if (l == r) return 0;
  int mid = l + (r - l + 1) / 2 - 1;
  // 推到栈里面
  for (int i = l; i <= r; i++) push(a[i], i);
  // 找到最大合法切割位置
  int best = 0;
  for (int i = r; i >= l; i--) {
    while (val[top[a[i]]] - (i - l + 1) > mid) top[a[i]] = nxt[top[a[i]]];
    if (val[top[a[i]]] - (i - l + 1) + 1 > i) best = max(best, val[top[a[i]]] - (i - l + 1) + 1);
  }
  // 清空栈
  id = 0;
  for (int i = l; i <= r; i++) top[a[i]] = 0;
  // 左边可能还能切
  if (!best) return 0;
  return dfs(l, best - 1) + 1;
}

int main() {
  ios::sync_with_stdio(false);
  cin.tie(nullptr);
  cin >> n >> q;
  for (int i = 1; i <= n; i++) cin >> a[i];
  for (int i = 1; i <= q; i++) {
    int l, r;
    cin >> l >> r;
    cout << dfs(l, r) << "\n";
  }
  return 0;
}
```
