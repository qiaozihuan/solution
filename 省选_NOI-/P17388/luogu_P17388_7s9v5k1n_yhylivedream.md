笑点解析：考试把 $(1.618)^2$ 算成 $3.236$ 了。

首先发现 $rc\le 400$，所以 $\min(r,c)\le 20$，这个可以状压，具体的考虑状压行，如果 $r\ge c$ 就反转矩阵。

考虑互不侵犯，直接设计 $f_{i,S}$ 表示第 $i$ 列，这一列开机的服务器集合为 $S$，转移枚举上一列的状态 $S'$，要求 $S\cap S'=\varnothing$。直接枚举是 $O(c4^r)$，可以枚举子集或者 SOS DP 优化，但这不是本文的主题。

来点剪枝，发现有很多状态不合法，预处理出每列合法的状态。

对于每一列，处理出值为 $2$ 的集合 $S_1$ 和 $1,2$ 的集合 $S_2$，则 $S_1\sube S$，$S\sube S_2$，不满足的舍掉。然后如果 $S$ 中有相邻的 $1$，也要舍掉。再去转移，你发现过了。

上面剪枝其实是有道理的。设长度为 $x$ 的没有相邻 $1$ 的 $S$ 的个数为 $f_x$，分讨末尾得到 $f_{x}=f_{x-1}+f_{x-2}$，初始状态 $f_0=0,f_1=2$，发现这个就是斐波那契数列向右平移两位。斐波那契以 $\phi\approx1.618$ 为指数增长，所以总时间复杂度为 $O(c\phi^{2r})$ 约等于 $O(c(2.617)^r)$，最坏情况下矩阵全为 $1$，复杂度大约 $6\times 10^9$，但常数小，能过。

```cpp
#include <bits/stdc++.h>

using namespace std;

const int kMaxN = 405, kMaxS = 20000;
const int kM = 998244353, kInf = 1e9;

struct Node {
  int mx, c;
};

int r, c, cnt, bt[kMaxN], vis[kMaxN], pc[1 << 20];
int v[2][kMaxS], sz[2];
Node f[2][kMaxS];
string g[kMaxN];

void W(int n, int m, int bt[], int vis[], int cnt) {
  for (int i = 1; i < (1 << m); i++) pc[i] = pc[i >> 1] + (i & 1);
  sz[0] = 1, v[0][0] = 0, f[0][0] = {0, 1};
  for (int i = 1; i <= n; i++) {
    int t = 0;
    for (int S = 0; S < (1 << m); S++) {
      if ((S & (S << 1)) || (S & (S >> 1))) continue;
      if ((S | bt[i]) != S || (S & vis[i]) != S) continue;
      v[i & 1][t++] = S;
    }
    sz[i & 1] = t;
    for (int S = 0; S < sz[i & 1]; S++) {
      int x = v[i & 1][S], o = pc[x];
      int mx = -kInf, c = 0;
      for (int S_ = 0; S_ < sz[(i & 1) ^ 1]; S_++) {
        if (x & v[(i & 1) ^ 1][S_]) continue;
        int val = f[(i & 1) ^ 1][S_].mx + o;
        if (val > mx) mx = val, c = f[(i & 1) ^ 1][S_].c;
        else if (val == mx) {
          c += f[(i & 1) ^ 1][S_].c;
          if (c >= kM) c -= kM;
        }
      }
      f[i & 1][S] = {mx, c};
    }
  }
  int mx = -kInf, c = 0;
  for (int i = 0; i < sz[n & 1]; i++) {
    int val = f[n & 1][i].mx;
    if (val > mx) mx = val, c = f[n & 1][i].c;
    else if (val == mx) {
      c += f[n & 1][i].c;
      if (c >= kM) c -= kM;
    }
  }
  cout << mx - cnt << ' ' << c;
}

int main() {
  cin.tie(0)->sync_with_stdio(0);
  cin >> r >> c;
  for (int i = 0; i < r; i++) cin >> g[i];
  if (r <= c) {
    for (int j = 1; j <= c; j++)
      for (int i = 0; i < r; i++) {
        if (g[i][j - 1] == '2') bt[j] |= (1 << i), cnt++;
        if (g[i][j - 1] != '0') vis[j] |= (1 << i);
      }
    W(c, r, bt, vis, cnt);
  } else {
    for (int i = 1; i <= r; i++)
      for (int j = 0; j < c; j++) {
        if (g[i - 1][j] == '2') bt[i] |= (1 << j), cnt++;
        if (g[i - 1][j] != '0') vis[i] |= (1 << j);
      }
    W(r, c, bt, vis, cnt);
  }
}
```

甚至跑的比轮廓线 DP 快。
