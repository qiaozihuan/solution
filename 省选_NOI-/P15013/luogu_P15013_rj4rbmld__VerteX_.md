首先啊，从一个点 $i$ 出发走 $n+k$ 次，会到达图上对应一点 $a(i)$，而图的点数总共就只有 $n$ 个，且每个点的出边只有一条，所以每个点都会在某移动中的某一刻到达一个环，而 $a(i)$ 必须在环上，且已经在环上的点接下来的轨迹只能在这个环上。

这样我们就可以初步判掉一组数据是否有解，即检查 $a(i)$ 是否都在环上。

```cpp
// 计算入度
for (int i = 1; i <= n; ++i)
  indeg[a[i]]++;

// 拓扑排序，移除不在环上的点
queue<int> q;
for (int i = 1; i <= n; ++i)
  if (indeg[i] == 0)
    q.push(i);

while (!q.empty()) {
  int u = q.front();
  q.pop();
  int v = a[u];
  indeg[v]--;
  if (indeg[v] == 0)
    q.push(v);
}

// 标记环上的点
for (int i = 1; i <= n; ++i) 
  if (indeg[i] > 0)
    in_cycle[i] = 1;
  else
    in_cycle[i] = 0;

// 每个点的 a[i] 必须在环上
for (int i = 1; i <= n; ++i)
  if (!in_cycle[a[i]])
    return 0;

```

记 $b(i)$ 表示图上 $i$ 所指向的点，令 $m=n+k$，题目要求我们构造 $b$ 映射，使得 $b^m=a$。

对于每个 $a(i)$，它也有对应要到达的点 $a^2(i)$，这个点也有它要到达的点，由于它们在同一个环上，那么它们也构成一个环。

对于 $b$ 中一个环，他的长度为 $c$，则经过 $m$ 次 $b$ 映射后这个环会分裂成 $d=\gcd(c,m)$ 个环，每个环的长度为 $L=\frac{c}{d}$，这个环也是 $a$ 中的某个环。

于是就有 $d=\gcd(c,m)=d\gcd(L,\frac{m}{d})$，那么对 $d$ 的约束即为 $d|m$ 且 $\gcd(L,\frac{m}{d})=1$。

记 $a$ 中长度为 $L$ 的环共有 $cnt_L$ 个，则我们需要找到一个方法将 $cnt_L$ 分解成若干符合条件的 $d$ 的和。

```cpp
// 对每个长度 L > 1 检查
for (int L = 2; L <= n; ++L) {
  int cnt = cnt_len[L];
  if (cnt == 0)
    continue;

  // 收集所有符合的 d（满足 d|m 且 gcd(L, m/d)=1）
  vector<int> D;
  for (int d = 1; d <= cnt; ++d) {
    if (m % d == 0) {
      ll e = m / d;
      if (gcd((ll)L, e) == 1)
        D.push_back(d);
    }
  }

  if (D.empty())
    return 0;

  // 如果 1 是 d，那么一定可行
  if (D[0] == 1)
    continue; // D 有序，1 若存在必在首位

  // 如果只有一个 d，则 cnt 必须能被它整除
  if (D.size() == 1) {
    int d = D[0];
    if (cnt % d != 0)
      return 0;
    continue;
  }

  // 多个 d：使用 BFS 判断 cnt 是否可表示为这些 d 的和（模最小的 d）
  int d0 = D[0];
  vector<bool> reach(d0, 0);
  queue<int> qq;
  reach[0] = 1;
  qq.push(0);
  while (!qq.empty()) {
    int r = qq.front();
    qq.pop();
    for (int d : D) {
      int nr = (r + d) % d0;
      if (!reach[nr]) {
        reach[nr] = 1;
        qq.push(nr);
      }
    }
  }
  if (!reach[cnt % d0])
    return 0;
}

// L=1 总是可行，无需检查
return 1;
```

那么，这题就写完了。

## AC Code
```cpp
#include <algorithm>
#include <iostream>
#include <queue>
#include <vector>
using namespace std;
using ll = long long;
const int N = 5e5 + 5;
int T, n;
ll k, m;
int a[N];
int indeg[N];
bool in_cycle[N];
bool vis[N];
int cnt_len[N];
inline ll gcd(ll a, ll b) {
  static ll tmp;
  while (b) {
    tmp = b;
    b = a % b;
    a = tmp;
  }
  return a;
}
bool check() {
  m = n + k;
  fill(indeg + 1, indeg + n + 1, 0);
  fill(in_cycle + 1, in_cycle + n + 1, 0);
  fill(vis + 1, vis + n + 1, 0);
  fill(cnt_len + 1, cnt_len + n + 1, 0);
  for (int i = 1; i <= n; ++i)
    indeg[a[i]]++;
  queue<int> q;
  for (int i = 1; i <= n; ++i)
    if (indeg[i] == 0)
      q.push(i);
  while (!q.empty()) {
    int u = q.front();
    q.pop();
    int v = a[u];
    indeg[v]--;
    if (indeg[v] == 0)
      q.push(v);
  }
  for (int i = 1; i <= n; ++i)
    if (indeg[i] > 0)
      in_cycle[i] = 1;
    else
      in_cycle[i] = 0;
  for (int i = 1; i <= n; ++i)
    if (!in_cycle[a[i]])
      return 0;
  for (int i = 1; i <= n; ++i)
    if (in_cycle[i] && !vis[i]) {
      int len = 0;
      int cur = i;
      while (1) {
        vis[cur] = 1;
        len++;
        cur = a[cur];
        if (cur == i)
          break;
      }
      cnt_len[len]++;
    }
  for (int L = 2; L <= n; ++L) {
    int cnt = cnt_len[L];
    if (cnt == 0)
      continue;
    vector<int> D;
    for (int d = 1; d <= cnt; ++d)
      if (m % d == 0) {
        ll e = m / d;
        if (gcd((ll)L, e) == 1)
          D.push_back(d);
      }
    if (D.empty())
      return 0;
    if (D[0] == 1)
      continue;
    if (D.size() == 1) {
      int d = D[0];
      if (cnt % d != 0)
        return 0;
      continue;
    }
    int d0 = D[0];
    vector<bool> reach(d0, 0);
    queue<int> qq;
    reach[0] = 1;
    qq.push(0);
    while (!qq.empty()) {
      int r = qq.front();
      qq.pop();
      for (int d : D) {
        int nr = (r + d) % d0;
        if (!reach[nr]) {
          reach[nr] = 1;
          qq.push(nr);
        }
      }
    }
    if (!reach[cnt % d0])
      return 0;
  }
  return 1;
}
int main() {
  ios::sync_with_stdio(0);
  cin.tie(0), cout.tie(0);
  cin >> T;
  while (T--) {
    cin >> n >> k;
    for (int i = 1; i <= n; i++)
      cin >> a[i];
    cout << (check() ? "Yes\n" : "No\n");
  }
  return 0;
}
```
