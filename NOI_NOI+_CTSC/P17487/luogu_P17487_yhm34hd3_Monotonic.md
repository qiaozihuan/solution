题目相当于求一个点在进行 $k$ 次二维前缀异或和后的值。

异或相当于求和对二取模，考虑一维的情况，做 $k$ 次前缀和的生成函数为

$$ 
\begin{aligned}
  f(x) &= f(x)=\frac{1}{(1-x)^k} \\
                 &= \sum_{n \ge 0} \binom{n+k-1}{k-1}x^n
\end{aligned}
$$

即每个位置对其后 $d$ 个位置的贡献系数为 $\binom{d+k-1}{k-1}$。异或情况下的贡献即为
$$\binom{d+k-1}{k-1} \mod 2$$

记 $b_p(x)$ 表示 $x$ 二进制下第 $p$ 位。由 Lucas 定理，上式要为 $1$ 则需要在二进制的每一位下均有 $b_p(d+k-1) \ge b_p(k-1)$，这等价于 $d 
\& (k-1) = 0$。于是我们得到了一维情况下做 $k$ 次前缀异或和的公式为

$$f_{k,x} = \bigoplus_{
\substack{0\le i\le x\\ i \& (k-1)=0}}f_{0,x-i}$$

回到二维，由于异或的性质，你可以把它看作先对每一行做前缀异或，再对每一列列做前缀异或，并且行列是独立的，所以我们有

$$f_{k,x,y} = \bigoplus_{
\substack{0\le i\le x,0\le j\le y\\ i \& (k-1)=0 \\ j \& (k-1) = 0}}f_{0,x-i,y-j}$$

由于本题中 $n \le 4000$，所以 $(k-1)$ 在超过 $2^{12}$ 的二进制位全是没用的，所以我们就把 $k$ 缩小到了 $4096$ 的范围内。

为了方便，以下记 $k$ 为 $(k-1) \mod 4096$。

考虑分块，把 $k$ 拆成前 $B$ 为和后 $(12-B)$ 位。

对于前 $B$ 位数，我们预处理
$$G(M)_{x,y}=\bigoplus_{
\substack{0\le i\le x,0\le j\le y\\ i \& M=0 , j \& M = 0}}f_{0,x-i,y-j}$$

其中 $M$ 表示后 $B$ 位中**允许使用**的位。

对于后 $(12-B)$ 位，我们直接暴力枚举所有符合条件的情况。即记前 $B$ 位后 $(12-B)$ 位**允许使用**的位分别为 $M$ 和 $N$（即 $k$ 前 $B$ 位后 $(12-B)$ 位取反），我们枚举 $N$ 的子集 $S$，其后 $B$ 位的贡献已在 $G(M)_{x-2^BS,y-2^BS}$ 处预处理。

考虑 $G(M)$ 怎么算，我们找到 $M$ 二进制下的最低位 $d$，类似二维前缀和从 $G(M\oplus d)$ 处转移即可，即

$G(M)_{x,y} =  G(M\oplus d)_{x,y}\oplus G(M\oplus d)_{x-d,y}\oplus G(M\oplus d)_{x,y-d}\oplus G(M\oplus d)_{x-d,y-d}$

可以用 bitset 优化。

于是复杂度为 $O(\frac{2^Bn^2}{w}+4^{12-B}q)$，取 $B=8$，卡常可以通过。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define mk make_pair
#define fi first
#define se second
#define pii pair<int,int>
using namespace std;
const int N = 4010;
int n;
vector<int> v[N];
bitset<N> G[256][N];
void init(vector<vector<bool>> F,int _n){
    n = _n;
    for(int i=0;i<n;i++)
        for(int j=0;j<n;j++)
            G[0][i][j] = F[i][j];
    for(int s=1;s<256;s++){
        int d = s&(-s),pre = s^d;
        for(int i=0;i<n;i++){
            G[s][i] = G[pre][i]^(G[pre][i]<<d);
            if(i >= d) G[s][i] ^= G[pre][i-d]^(G[pre][i-d]<<d);
        }
    }       
}
vector<bool> query(vector<array<int,3>> ask){
    vector<bool> ans;
    for(auto [k,x,y] : ask){
        if(k == 0){
            ans.push_back(G[0][x][y]);
            continue;
        }
        k = (k-1)%4096;
        int L = k%256,rH = (k>>8);
        bool r = 0;
        auto &A = G[(~L)&255];
        int H = (~rH) & 15;
        for(int sx=H;;sx=(sx-1)&H){
            for(int sy=H;;sy=(sy-1)&H){
                int i = x-(sx << 8);
                int j = y-(sy << 8);
                if (i >= 0 && j >= 0)
                    r ^= A[i][j];
                if(!sy) break;
            }
            if(!sx) break;
        }
        ans.push_back(r);
    }
    return ans;
}
```
