# P9417 [POI 2021/2022 R1] Druk 题解
## 题意简述
[题目传送门](/problem/p9417)

[更好的阅读体验](/article/dbf9owae)

给定 $n\times m$ 的只有小写字母的矩阵。你需要指定一个长度为 $L$ 的字符串并将它分别变为 $1\times L$ 和 $L\times 1$ 的字符矩阵。问有多少个 $L$ 使得存在长度为 $L$ 的字符串变为字符矩阵后能够不重不漏的覆盖整个矩阵。

## 分析
首先可以注意到，$L$ 可以成为答案的前提条件是 $L\mid n$ 或 $L\mid m$，这样就决定了答案的 $L$ 不超过 $\sqrt {\max(n,m)}\approx 31$ 个，可以暴力枚举。

同时，我们枚举的模式串的第一个字符一定是第一行第一列的字符，且枚举的模式串必定在第一行或第一列出现过，否则第一行和第一列就无法被匹配。

那么，可能的答案串最多就只有 $2\times \sqrt {\max(n,m)}\approx 62$ 个了，同样也是很小的。

接下来考虑对于每个模式串如何判断能否覆盖整个矩阵。

首先如果整个矩阵只有一种字符，那么满足 $L\mid n$ 或 $L\mid m$ 的所有 $L$ 都可以成为答案。

对于其他情况，我们以下方 $3\times 4$ 的字符矩阵举例：
```txt
klkl
kklk
lkll
```

当模式串为 `kl` 时，对于第一行第三列的字符 `k`，它既可以向右匹配，也可以向下匹配。

但我们注意到，如果向下匹配，第一行第四列的字符 `l` 将无法被匹配。

因此，在这个示例中，我们可以发现当模式串可以同时向右和向下匹配时，向右匹配一定不会更劣。

这个结论可以推广到一般情况，这里给出一个较为感性的证明：

由于我们是从上往下一行一行进行匹配，当模式串可以在当前位置向右匹配时，此时显然右边的字符串不存在上方匹配下来的可能。此时，若右边的字符串本身不能与模式串匹配，那么模式串在当前位置向右匹配一定是不劣的。否则右边的字符串将有可能无法完成匹配。

有了这个结论的支撑，接下来只要按照做法模拟即可。

时间复杂度为 $O(n\times m)$。

## Code
```cpp
#include<bits/stdc++.h>
#define QWQ

using namespace std;
const int MAXN = 1005;
int n, m;
string s[MAXN];
vector<int> ans;
inline void print(){
  sort(ans.begin(), ans.end());
  ans.erase(unique(ans.begin(), ans.end()), ans.end());
  cout << ans.size() << '\n';
  for (auto v : ans){
    cout << v << ' ';
  }
}
bool vis[MAXN][MAXN];
bool check(string t){
  int T = t.size();
  t = ' ' + t;
  for (int i = 1; i <= n; i++){
    for (int j = 1; j <= m; j++){
      vis[i][j] = 0;
    }
  }
  int CNT = 0;
  for (int i = 1; i <= n; i++){
    for (int j = 1; j <= m; j++){
      if (!vis[i][j] && j + T - 1 <= m){
        bool f = 1;
        for (int k = j; k < j + T && f; k++){
          if (vis[i][k] || s[i][k] != t[k - j + 1]){
            f = 0;
          }
        }
        if (f){
          for (int k = j; k < j + T; k++){
            vis[i][k] = 1;
            CNT++;
          }
        }
      }
      if (!vis[i][j] && i + T - 1 <= n){
        bool f = 1;
        for (int k = i; k < i + T && f; k++){
          if (vis[k][j] || s[k][j] != t[k - i + 1]){
            f = 0;
          }
        }
        if (f){
          for (int k = i; k < i + T; k++){
            vis[k][j] = 1;
            CNT++;
          }
        }
      }
    }
  }
  return CNT == n * m;
}
signed main(){
  ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
  #ifndef QWQ
  freopen("print.in", "r", stdin);
  freopen("print.out", "w", stdout);
  #endif
  cin >> n >> m;
  for (int i = 1; i <= n; i++){
    cin >> s[i];
    s[i] = ' ' + s[i];
  }
  for (int i = 1; i <= n; i++){
    if (n % i == 0 || m % i == 0){
      string s;
      for (int k = 1; k <= i; k++){
        s.push_back(::s[k][1]);
      }
      if (check(s)){
        ans.push_back(i);
      }
    }
  }
  for (int i = 1; i <= m; i++){
    if (m % i == 0 || n % i == 0){
      string s;
      for (int k = 1; k <= i; k++){
        s.push_back(::s[1][k]);
      }
      if (check(s)){
        ans.push_back(i);
      }
    }
  }
  print();
  return 0;
}
```
