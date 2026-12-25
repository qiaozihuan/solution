# [P5242 [USACO19FEB] Cow Dating P](https://www.luogu.com.cn/problem/P5242)
## Description
有 $N$ 个事件，第 $i$ 个事件发生的概率为 $p_i$（$p_i \in (0,1)$，且事件相互独立）。  
求出对于任意区间，区间内事件发生且仅发生一件的概率的最大值。  
## Solution
先考虑对于一个区间，如何计算区间内发生且仅发生一件的概率。  
假定计算的区间是 $[l,r]$。  
枚举每一个发生的事件，其他事件都没有发生。  
根据加法原理和乘法原理，$\operatorname{P}(l,r)=\sum_{i \in [l,r]} p_i \prod_{j \in [l,r] \land j \ne i}(1-p_j)$。  

考虑优化计算。  
容斥掉 $j \ne i$，则 $\operatorname{P}(l,r)=\sum_{i \in [l,r]} \frac{p_i}{1-p_i} \prod_{j \in [l,r]}(1-p_j)$。  
连乘是一个区间乘积的形式，可以使用前缀积优化。  
令 $mul_i=\prod_{j=1}^{i} (1-p_j)$（特别地，$mul_0=1$），那么 $\prod_{j \in [l,r]}(1-p_j)=\frac{mul_r}{mul_{l-1}}$。  
把连续积提出来，得到 $\operatorname{P}(l,r)=\frac{mul_r}{mul_{l-1}}\sum_{i \in [l,r]} \frac{p_i}{1-p_i}$。  
另一个因式是一个连续和，可以使用前缀和优化。  
令 $sum_i=\sum_{j=1}^i \frac{p_j}{1-p_j}$（特别地，$sum_0=0$），那么 $\sum_{i \in [l,r]} \frac{p_i}{1-p_i}=sum_r-sum_{l-1}$。  
那么 $\operatorname{P}(l,r)=\frac{mul_r}{mul_{l-1}}(sum_r-sum_{l-1})$。  

考虑枚举右端点，然后对于每一个合法左端点计算答案。  
令 $f_r$ 为区间右端点为 $r$ 时的最大概率。  
枚举左端点，得到 $f_r=\max_{l \in [1,r]}\frac{mul_r}{mul_{l-1}}(sum_r-sum_{l-1})$。  
由于与 $l$ 相关的下标只有 $l-1$ 而没有 $l$，不妨令区间为 $(l,r]$。  
有 $f_r=\max_{l \in [0,r)}\frac{mul_r}{mul_l}(sum_r-sum_l)$。  
时间复杂度 $O(n^2)$，可以通过 $N \le 4000$ 的部分。  

考虑优化。  
右边的项与 $l,r$ 都有关，但是可以提出因式 $mul_r$。  
令 $g_r=\frac{f_r}{mul_r}$。  
$g_r$ 的转移就是 $g_r=\max_{l \in [0,r)}mul_{l}^{-1}(sum_r-sum_l)$。  
发现 $g_r$ 的转移满足斜率优化的形式。  
展开得到 $g_r=mul_l^{-1}sum_r-mul_l^{-1}sum_l$。  
移项得到 $mul_l^{-1}sum_l=sum_rmul_l^{-1}-g_r$。  
是 $y=kx+b$ 的形式。  
其中 $y=mul_l^{-1}sum_l,k=sum_r,x=mul_l^{-1},b=-g_r$。

将一个 $l$ 表示成点 $(mul_l^{-1},mul_l^{-1}sum_l)$。  
对于一个 $r$，转移就是将斜率 $k=sum_r$ 代入之后计算截距 $b$。  

由于 $mul$ 为正，那么 $f_r$ 最大时 $g$ 也最大，则 $-g_r$ 应该尽量小，需要求出最小的截距。  
最小截距对应维护下凸壳。  

随着 $l$ 增大，横坐标 $x=mul_l^{-1}$ 增大。  
因为 $mul$ 每次乘一个 $(0,1)$ 间的实数 $(1-p_i)$，所以 $mul$ 严格单调递减，$mul^{-1}$ 自然严格单调递增。  
随着 $r$ 增大，斜率 $k=sum_r$ 也增大。  
因为 $sum$ 每次加上 $\frac{p_i}{1-p_i} \in (0,\infty)$，所以 $sum$ 也是严格单调递增的。  

横坐标和斜率都单调递增，可以直接使用单调队列维护下凸壳。 

对于 $x$，$y$ 两点之间直线斜率的计算：  
$\large k=\frac{\Delta y}{\Delta x}=\frac{\frac{sum_y}{mul_y}-\frac{sum_x}{mul_x}}{\frac{1}{mul_y}-\frac{1}{mul_x}}=\frac{sum_ymul_x-sum_xmul_y}{mul_x-mul_y}$。  
根据上面的推导，点的横纵坐标都是单调递增的，因此不用考虑横纵坐标相等的特殊情况。  

初始将 $0$ 入队，然后遍历右端点更新答案。  
每次将斜率小于 $r$ 斜率的全部出队，此时凸壳最左边的点就是最优点。  
然后维护下凸壳的斜率单调递增，再加入点 $r$。

复杂度 $O(n)$，可以 AC。
## Code
防止卡精度开了 `long double`，不过也没测精度问题。

注意输入输出格式。
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ld long double
#define rep(a,b,c) for(int a=(b);a<=(c);++a)
const int N = 1e6 + 5, V = 1e6;
int n;
ld p[N];
ld mul[N], sum[N];
inline ld slope(int x, int y){
  return(sum[y] * mul[x] - sum[x] * mul[y]) / (mul[x] - mul[y]);
}
int q[N], ql, qr;
ld ans;
int main(){
  ios::sync_with_stdio(false);
  cin.tie(0), cout.tie(0);
  cin >> n;
  rep(i, 1, n) cin >> p[i], p[i] /= V;
  mul[0] = 1;
  rep(i, 1, n) mul[i] = mul[i - 1] * (1 - p[i]);
  rep(i, 1, n) sum[i] = sum[i - 1] + p[i] / (1 - p[i]);
  q[ql = qr = 1] = 0;
  rep(i, 1, n){
    while (ql < qr && slope(q[ql], q[ql + 1]) < sum[i])++ql;
    int j = q[ql];
    ans = max(ans, mul[i] / mul[j] * (sum[i] - sum[j]));
    while (ql < qr && slope(q[qr - 1], q[qr]) > slope(q[qr], i))--qr;
    q[++qr] = i;
  }
  cout << (int)floor(ans * V) <<  '\n';
  return 0;
}
```
