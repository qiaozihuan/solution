题目中最难的限制是 LCS 长度为 $i$，我们先考虑一种最暴力的 dp：令 $S$ 为已知的串，$T$ 为未知的串，$f_{T,i}$ 表示当未知串为 $T$ 时，和 $S$ 匹配到第 $i$ 位的 LCS，这是很容易转移的，复杂度难以计量。

考虑优化，我们把 $f_{T,i}$ 压缩成 $f'_{T}$，也就是 $f'_{T}=\{f_{T,0},f_{T,1},\cdots,f_{T,|S|}\}$，我们考虑最关键的一步，把答案和状态换维。定义 $g_{f'_T}$ 为当 $T$ 与 $S$ 的前 $i$ 位匹配的的状态数组为 $f'_T$ 时，$T$ 的方案数。

然后你可能会想：这时间复杂度还是爆炸啊！考虑重新观察一下 $\mathcal O(n^2)$ 求 LCS 的状态转移方程：

$$dp_{i,j}=\max\{dp_{i-1,j}, dp_{i,j-1},dp_{i-1,j-1}+\color{red}{[S_i=T_j]}\color{black}\}$$

发现每次转移最多比转移过来的多 $1$，于是我们可以把状态数组差分：令 $g_{f'_T}$ 为 $T$ 与 $S$ 的前 $i$ 位匹配的的**差分**状态数组为 $f'_T$ 时，$T$ 的方案数。此时 $f'_T$ 每位只可能是 $0/1$，于是就可以状压了，至于判断是否出现 $\texttt{NOI}$，这个可以再加一维，比较简单。时间复杂度 $\mathcal O(3nk2^k)$，这理论是跑不过的。观察有大部分状态数组是不存在的，于是我们在转移的时候判断一下当前状态值是否为 $0$ 即可，这个剪枝快的有点太神秘了。

像这种基于一种 dp 结果为状态 dp 被称为 **dp 套 dp**，一般是令 $F_{state, f}$ 表示在另一种 dp 转移时状态为 $state$ 且值为 $f$ 的方案数，且 $F$ 一般是在另一种 dp 的转移自动机上转移的，这题因为建出自动机没用，所以不建立，需要建立的见 [[ZJOI2019] 麻将](https://www.luogu.com.cn/problem/P5279) 一题。

代码不长。


```cpp
void add(int &a, int b) { a = a + b >= P ? a + b - P : a + b; }
void dec(int S, int (&a)[15]) { 
  a[0] = 0; 
  for (int i = 0; i < l; i ++) 
    a[i] = (S >> i & 1) + a[max(0ll, i - 1)]; 
}

void enc(int &S, int a[15]) { 
  S = 0; 
  for (int i = l - 1; ~i; i --) 
    S = (S << 1) + a[i] - (i ? a[i - 1] : 0); 
}

int ins(char t, int S) { 
  int dp[15], pr = 0; dec(S, dp);
  for (int i = 0; i < l; i ++) { 
    int tmp = pr + (s[i] == t); 
    pr = dp[i], dp[i] = max({tmp, dp[i], dp[max(0ll, i - 1)]}); 
  } 
  
  return enc(S, dp), S; 
}

void mov(int S, int k) { 
  if (!f[nw][S][k]) return ; 
  
  int t = f[nw][S][k];
  if (!k) 
    add(f[nw ^ 1][ins('N', S)][1], t), 
    add(f[nw ^ 1][ins('O', S)][0], t), 
    add(f[nw ^ 1][ins('I', S)][0], t);
  else if (k - 1) 
    add(f[nw ^ 1][ins('N', S)][1], t), 
    add(f[nw ^ 1][ins('O', S)][0], t);
  else 
    add(f[nw ^ 1][ins('N', S)][1], t), 
    add(f[nw ^ 1][ins('O', S)][2], t), 
    add(f[nw ^ 1][ins('I', S)][0], t);
}

signed main() { 
  n = read(), l = read();
  scanf("%s", s), f[nw][0][0] = 1;
  for (int i = 1; i <= n; i ++, nw ^= 1) {
    for (int j = 0; j < (1 << l); j ++) 
      for (int k : {0, 1, 2}) f[nw ^ 1][j][k] = 0;
    for (int j = 0; j < (1 << l); j ++) 
      for (int k : {0, 1, 2}) mov(j, k);
  }

  for (int j = 0; j < (1 << l); j ++) 
    for (int k : {0, 1, 2}) { 
      int t = __builtin_popcount(j); 
      (ans[t] += f[nw][j][k]) %= P; 
    }

  for (int i = 0; i <= l; i ++) printf("%lld\n", ans[i]);
  
  return 0;
}
```
