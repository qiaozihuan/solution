### [P17847 猫猫的表白小作文](https://www.luogu.com.cn/problem/P17847)

首先，前缀 $P$ 的收益等于末尾单词的价值之和。这是经典套路：对单词建出 ACAM，设 $P$ 对应状态 $p$，则单词 $T$ 在末尾当且仅当 $T$ 对应的状态 $t$ 是 $p$（在失配树上）的祖先。于是，算出每个状态的总价值 $c_i$ 为其所有祖先的价值之和。

那么问题转化为在 ACAM 的转移图上走 $n$ 步，要求最大化经过的点权和减去边权和（边权就是对应字符的讨厌程度）。直接 DP 是 $\mathcal{O}(nm|\Sigma|)$，无法接受。

观察题目还给了什么内容。允许 $S$ 含空格，且字符串收益是去掉末尾空格之后再计算的。因此，如果在当前字符串（设对应状态 $p$）后添加一个空格，那么新字符串的收益仍为 $c_p$。

一个问题是，如果加了空格，那么在加入下一个不是空格的字符之前需要强制移到根节点（因为任何单词都不含空格）。不过稍微想想就会发现这个担心是多余的：如果能在一个价值较大的状态不停的加空格，为什么还要往别的地方走呢？

因此，路径一定是先走到某个状态 $p$，满足 $c_p$ 不小于经过的所有状态的价值，然后一直原地踏步。否则将路径调整为在最大值原地踏步一定不劣，因为移动会有边权的负收益。

进一步地，如果走到最大值之前有环，那么把环去掉换成相同长度的在最大值的原地踏步一定不劣。

只需在 ACAM 的转移图上走 $\min(n, m)$ 步即可，剩下的部分全部用原地踏步替代。

时间复杂度 $\mathcal{O}(m\min(n, m)|\Sigma|)$。

```cpp
#include <bits/stdc++.h>
using namespace std;
constexpr int N = 1e3 + 5;
constexpr int S = 26;
using ll = long long;
void cmax(int &x, int y) {x = x > y ? x : y;}
int n, m, k, d[S], f[N][N];
int node, son[N][S], fa[N], val[N];
void ins(string s, int v) {
  int p = 0;
  for(char it : s) {
    if(!son[p][it - 'A']) son[p][it - 'A'] = ++node;
    p = son[p][it - 'A'];
  }
  val[p] += v;
}
void build() {
  queue<int> q;
  for(int i = 0; i < S; i++) if(son[0][i]) q.push(son[0][i]);
  while(!q.empty()) {
    int t = q.front(); q.pop();
    val[t] += val[fa[t]];
    for(int i = 0; i < S; i++) {
      if(son[t][i]) fa[son[t][i]] = son[fa[t]][i], q.push(son[t][i]);
      else son[t][i] = son[fa[t]][i];
    }
  }
}
int main(){
  ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
  cin >> n >> m >> k;
  for(int i = 1, v; i <= k; i++) {
    string s;
    cin >> s >> v, ins(s, v);
  }
  for(int i = 0; i < S; i++) cin >> d[i];
  build();
  memset(f, 0xcf, sizeof(f)), f[0][0] = 0;
  ll ans = 0;
  for(int i = 0; i <= n && i <= m; i++) {
    for(int j = 0; j <= node; j++) {
      f[i][j] += val[j];
      ans = max(ans, f[i][j] + 1ll * (n - i) * val[j]);
      for(int k = 0; k < S; k++) {
        cmax(f[i + 1][son[j][k]], f[i][j] - d[k]);
      }
    }
  }
  cout << ans << "\n";
  return 0;
}
```
