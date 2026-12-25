# 思路
## step 1 区间dp

首先意识到是区间dp，那么先想办法搞一个状态出来。

## step 2 $O(n^4)$ 做法

令 $dp_{i, j, k}$ 表示区间 $[i,j]$ 合并后编号为 $k$ 的概率（此处的概率指的是单独考虑区间 $[i,j]$ 的概率，不考虑其他 $[1,n]$ 内的数，因此有 $\displaystyle {\sum_{k=i}^{j}{dp_{i,j,k}}}=1$。

转移方程就不写了。

## step 3 $O(n^3)$ 做法

我们发现我们每次计一个编号 $k$ 是无意义的，因为 $dp_{i,j,k}$ 的转移不需要编号的大小关系，其在转移方程中就已经确定了。

例如 $dp_{i,j,k}$ 要从 $dp_{i, m, k}$ 和 $dp_{m+1,j,l}$ 转移那么大致有一下两种情况：

1. **$\displaystyle \sum_{t=i}^m{s_t} > \sum_{t=m+1}^j{s_t}$**

此时 $l$ 显然不重要

2. **$\displaystyle \sum_{t=i}^m{s_t} = \sum_{t=m+1}^j{s_t}$**

此时因为在 $[i,m]$ 中的细胞编号一定小于 $[m+1, j]$，因此 $l$ 也不重要。

对于 $m+1 \le k \le j$ 的情况也是一样的。

那么我们接下来怎么处理呢，我们可以将每个编号分开处理。

设当前在处理编号 $u$。

$dp_{i,j}$ 表示区间 $[i,j]$ 合并后编号为 $u$ 的概率。

转移方程：

$$dp_{i,j}=\sum_{k=u}^{j-1}{dp_{i,k}} \times [ \space [i,k] \text{ 与 } [k+1,j] \text{ 合并后的产物是 } u \space ]+\sum_{k=i+1}^{u}{dp_{k,j}} \times [ \space [i,k-1] \text{ 与 } [k,j] \text{ 合并后的产物是 } u \space ]$$ 
$[ \space ]$ 内的条件如果成立则值为 $1$，否则为 $0$。

注意到 $[ \space [i,j] \text{ 与 } [j+1,k] \text{ 合并后的产物是 } [i,j] \text{ 内的细胞} \space ]$ 具有单调性，因此我们可以根据这个进行双指针/二分。

二分会被卡，因此需要双指针。

再加一个前缀和就可以在 $O(n^3)$ 的时间内解决了。

时间复杂度 $O(n^3)$。

## step 3 优化至正解

我们发现我们的转移似乎是很烂的，有很多dp状态没有用到。

此时有一个小套路——可以将区间dp转移的倒过来，用 $dp_{1,n}=1$ 作为初始状态，$dp_{i,i}$ 是答案。

那么这样了话dp状态就是 $dp_{i,j}$ 表示区间 $[i,j]$ 内的数是编号的概率（即在原来的转移中，$i \le u \le j$ 的概率）。

考虑如何转移。

$$dp_{i,j}=\sum_{k=j+1}^{n}{\frac{1}{k-i} \times dp_{i,k} \times [ \space [i,j] \text{ 与 } [j+1,k] \text{ 合并后的产物是 } [i,j] \text{ 内的细胞}} \space ]+\sum_{k=1}^{i-1}{\frac{1}{j-k} \times dp_{k,j} \times [ \space [k, i-1] \text{ 与 } [i,j] \text{ 合并后的产物是 } [i,j] \text{ 内的细胞} \space ]}$$

和上面那个长的差不多，同样也可以用双指针+前缀和+后缀和优化，但是现在不需要枚举每个 $i$ 了。

时间复杂度 $O(n^2)$。

# 实现

逆元要预处理，否则会TLE。

同时注意可以开`int`的数组的要开`int`，否则会MLE。

::::success[代码]
```cpp
#include <bits/stdc++.h>
using namespace std;
#define fir first
#define sec second
#define low_b lower_bound
#define upp_b upper_bound
#define check(l, r, mid) (sa[mid]-sa[l-1] > sa[r]-sa[mid])
template <class Vec_T>
using vc=vector<Vec_T>;
const long long MOD=1e9+7;
long long imod(long long a){ return a-MOD*(a >= MOD); }

long long qpow(long long a, long long b){
    long long res=1;
    for(long long i=0;i <= 30;i++){
        if((b >> i) & 1){
            res=res*a%MOD;
        }
        a=a*a%MOD;
    }
    return res;
}
int ny_a[5005];
long long ny(long long a){
    return ny_a[a];
}
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    for(int i=1;i <= 5000;i++){
        ny_a[i]=qpow(i, MOD-2);
    }
    long long n;
    cin >> n;
    vc<long long> a(n+1), sa(n+1);
    vc<vc<int>> dp(n+1, vc<long long>(n+1));
    for(long long i=1;i <= n;i++){
        cin >> a[i];
        sa[i]=sa[i-1]+a[i];
    }
    vc<vc<int>> s1(n+2, vc<int>(n+2)), s2(n+2, vc<int>(n+2));
    vc<int> res1(n+1, n), res2(n+1, 1);
    dp[1][n]=1;
    s1[1][n]=s2[1][n]=ny(n-1);
    for(int len=n-1;len >= 1;len--){
        for(int i=1;i <= n-len+1;i++){
            int j=i+len-1;
            while(res1[i]-1 >= j && !check(i, res1[i], j)){
                res1[i]--;
            }
            while(res2[j]+1 <= i && check(res2[j], j, i-1)){
                res2[j]++;
            }
            dp[i][j]=imod(imod(s1[i][j+1]-s1[i][res1[i]+1]+MOD)+imod(s2[i-1][j]-s2[res2[j]-1][j]+MOD));
            s1[i][j]=imod(s1[i][j+1]+(long long)ny(j-i)*dp[i][j]%MOD);
            s2[i][j]=imod(s2[i-1][j]+(long long)ny(j-i)*dp[i][j]%MOD);
        }
    }
    for(long long i=1;i <= n;i++){
        cout << dp[i][i] << "\n";
    }
}
```
::::
