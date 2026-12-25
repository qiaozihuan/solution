我在考场上对着这个玩意儿想了一千秒钟的排列组合结果想起来这个东西应该不能这么搞，然后想了一会儿自动机就受到了启发。

我想到自动机是构建一个图，于是我也可以构建一个图，里面有 `a`、`b`、`c` 三个点，而相邻的两个字母中间连一条有向边。于是我发现，同构的字符串共用一个有向图，而且刚好跑完了所有的边所以这是一条欧拉路。

我想了一会儿觉得欧拉路计数可能是个 NP，于是我去求助 @[luogu_gza](/user/301255)，猫猫怎么这么可爱，然后他告诉我原来有个叫做 BEST 定理的东西，~~而后我想起来教练应该讲过但是我没听~~。

于是我直接把 BEST 定理拿过来，发现并不能直接用。

好消息是，因为这张图里面只有三个点，所以不需要用矩阵树定理，只需要直接把边直接组合一下就可以了。因为总共也就那么几种树。  
坏消息是，BEST 定理的无向图重边是分开记录的，但是字符串中不同位置的 `ab` 相互交换显然没有区别。于是我差点卡死了。

然后突然想到把重边的阶乘除掉的话就好了，顺便启发我在算出度的阶乘的时候也注意一下。

而后我又发现一个坏消息，BEST 定理算的是欧拉回路，但是我们这个题有可能起始和中止不一样，是一条不回的欧拉通路。不过这很简单，我们只需要从终点往起点多连一条边就好了，最后把这个影响退回去。

那么思路很顺畅，但是接下来的代码就一直写到下考。太悲哀了最后没有分。

::::info[code]

``` cpp
#include <bits/stdc++.h>
#define int long long

using namespace std;

const int N = 1e6 + 5, M = 5, mod = 1000000007;

int qpow(int a, int k){
  int ans = 1;
  while(k){
    if(k & 1)ans = 1ll * ans * a % mod;
    k >>= 1;
    a = 1ll * a * a % mod;
  }

  return ans;
}

int fact[N], invf[N];
int id[256], cnt;
string s;
int w[N];

int g[M][M], id2[M];
int in[M], out[M];

void solve() {
  memset(g, 0, sizeof(g));
  memset(in, 0, sizeof(in));
  memset(out, 0, sizeof(out));
  id['a'] = id['b'] = id['c'] = -1;
  cnt = 0;
  cin >> s;
  int n = s.size();
  s = ' ' + s;
  for (int i = 1; i <= n; i++) {
    if (id[s[i]] == -1) {
      id[s[i]] = ++cnt;
    }
    w[i] = id[s[i]];
  }
  if (cnt == 1) {
    if (n == 1) {
      cout << "3\n";
      return;
    }
    cout << "1\n";
    return;
  }
  for (int i = 1; i < n; i++) {
    g[w[i]][w[i + 1]]++;
    in[w[i + 1]]++, out[w[i]]++;
  }
  int ans = 0;
  for (int i = 1; i <= cnt; i++) {
    for (int j = 1; j <= cnt; j++){
      g[j][i]++, in[i]++, out[j]++;
      bool flg = 1;
      for(int t = 1; t <= cnt; t++) {
        flg &= (in[t] == out[t]);
      }
      if (flg) {
        int now = 1;
        int sz = 0;
        for(int t = 1; t <= cnt; t++) {
          if(t != i) {
            id2[++sz] = t;
          }
        }
        if (cnt == 2) {
          now = (in[id2[1]] - g[id2[1]][id2[1]]);
        } else {
          now = (((in[id2[1]] - g[id2[1]][id2[1]]) * (in[id2[2]] - g[id2[2]][id2[2]]) - g[id2[1]][id2[2]] * g[id2[2]][id2[1]]) % mod + mod) % mod;
        }
        for (int t = 1; t <= cnt; t++) {
          (now *= fact[in[t] - 1]) %= mod;
        }
        (ans += now) %= mod;
      }
      g[j][i]--, in[i]--, out[j]--;
    }
  }
  for (int a = 1; a <= cnt; a++) {
    for (int b = 1; b <= cnt; b++) {
      (ans *= invf[g[a][b]]) %= mod;
    }
  }
  cout << ans << '\n';
}

signed main() {
  ios::sync_with_stdio(0);
  cin.tie(0), cout.tie(0);
  fact[0] = 1;
  for (int i = 1; i < N; i++) {
    fact[i] = fact[i - 1] * i % mod;
  }
  invf[N - 1] = qpow(fact[N - 1], mod - 2);
  for (int i = N - 1; i; i--) {
    invf[i - 1] = invf[i] * i % mod;
  }
  int t;
  cin >> t >> t;
  while (t--) {
    solve();
  }
}
```

::::

所以大家遇到不太熟悉的题还是要写暴力啊。
