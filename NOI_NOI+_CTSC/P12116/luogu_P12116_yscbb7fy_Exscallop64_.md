## 题目简述

有两个 01 字符串 $s$ 和 $t$， $\vert s \vert = n$，$\vert t \vert = m$，同时给定 $s$ 和 $t$ 的最长公共**子串** $w$，长度为 $k$，现在你只知道 $n$、$m$、$k$、$w$，求可能的 $(s,t)$ 的数量，对 $998244353$ 取模，$n,m \le 10^2,\color{red} k \le \min(n,m,3)$。

## 思路

首先，我们考虑最长公共子串为 $w$ 的充要条件，不难知道条件如下：

+ 存在公共子串为 $w$。
+ 不存在长度为 $k+1$ 的公共子串。换言之，令 $s$ 中的所有长度为 $k + 1$ 的子串的集合为 $S$，同理 $t$ 中的所有长度为 $k + 1$ 的子串的集合为 $T$，则 $S \cap T = \varnothing$。

而 $\vert S\vert$ 和 $\vert T \vert$ 的最大大小为多少呢？总共有 $2^{k+1}$ 种长度为 $k + 1$ 的 01 串，每种可以选择在 $s/t$ 中是否出现，所以最大为 $2^{2^{k+1}}$，$k \le 3$，故最大为 $65536$。

所以我们可以考虑 DP，$dp_{i,j,x,s}$ 表示前 $i$ 位，最后 $k$ 位的字符串状压表示为 $j$，$x=1$ 表示已经出现过 $w$ 否则为没有，已经出现了的长度为 $k+1$ 的子串构成的集合为 $s$ 时的方案数，转移时枚举填什么，对状态进行相应的转移即可。

可以发现，令 $f_i = \sum\limits_{j=0}^{2^k-1} dp_{n,j,1,i}$，$g_i = \sum\limits_{j=0}^{2^k-1} dp_{m,j,1,i}$，则最后的答案为 $\sum\limits_{i \And j=0} f_ig_j$，$i \And j = 0$ 是因为要求 $S \cap T = \varnothing$。 

注意到这是一个集合并卷积，最后求第 $0$ 项的系数，直接 FMT/FWT 卷一卷就行，时间复杂度 $O(\max(n,m)2^k2^{2^{k+1}} + 2^{k+1}2^{2^{k+1}})$，空间复杂度 $O(\max(n,m)2^k2^{2^{k+1}})$，1 GB 开的下，可以滚动数组优化。

```cpp
#include<bits/stdc++.h>

using namespace std;

using ll = long long;

const int MAXN = 1e2 + 1, MOD = 998244353; 

int n, m, k, w, dp[MAXN][1 << 3][2][1 << 16], f[1 << 16], g[1 << 16], U;
string s;

void FWT_AND(int *f, int n, int op){
  n = 1 << n;
  for(int i = 1; i < n; i <<= 1){
    for(int j = 0; j < n; j += (i << 1)){
      for(int k = 0; k < i; k++){
        (f[j + k] += (f[j + k + i] * op + MOD) % MOD) %= MOD;
      }
    }
  }
}

int main(){
  cin >> n >> m >> k >> s;
  for(char ch : s) w = (w << 1) + ch - '0';
  U = 1 << (1 << k + 1);
  for(int i = 0; i < 1 << k; i++) dp[k][i][i == w][0] = 1;
  for(int i = k + 1; i <= max(n, m); i++){
    for(int j = 0; j < 1 << k; j++){
      for(int x : {0, 1}){
        for(int s = 0; s < U; s++){
          for(int v : {0, 1}){
            int t = (j << 1) + v;
            (dp[i][t % (1 << k)][x | (t % (1 << k) == w)][s | (1 << t)] += dp[i - 1][j][x][s]) %= MOD;
          }
        }
      }
    }
  }
  for(int i = 0; i < 1 << k; i++){
    for(int j = 0; j < U; j++){
      (f[j] += dp[n][i][1][j]) %= MOD;
      (g[j] += dp[m][i][1][j]) %= MOD;
    }
  }
  FWT_AND(f, 1 << k + 1, 1);
  FWT_AND(g, 1 << k + 1, 1);
  for(int i = 0; i < U; i++) f[i] = 1ll * f[i] * g[i] % MOD;
  FWT_AND(f, 1 << k + 1, -1);
  cout << f[0];
  return 0;
}
``````
