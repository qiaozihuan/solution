## 简要题意 
求 $1 \sim n$ 的排列中满足恰有 $k-1$ 个 $i$ 满足 $a_i>a_{i+1}$ 的排列个数。

**子任务 1 [4 分]**

- $N \le 10$ $~O(n!)$ 暴搜出所有排列，$O(n)$ check 即可。

**子任务 2 [20 分]**

- $N \le 300$  暂时不知道。

**子任务 3 [25 分]**

- $N \le 3\,000$ 我们设 $f[i][j]$ 表示考虑 $1 \sim i$ 这些数字，恰有 $j-1$ 个满足 $a_p>a_{p+1}$ 的位置时的方案数。由于转化后原题中的 $k$ 在此处计算到 $k-1$，故此处 $j$ 的取值范围为 $[1,k]$。那么考虑转移，当 $[1,i-1]$ 已经填入排列后，有 $j-1$ 个位置满足 $a_p>a_{p+1}$，现在加入 $i$，若 $i$ 插入到 $a_p>a_{p+1}$ 之间，发现一定满足 $a_p < i$ 且 $i >a_{p+1}$，故不影响 $a_p>a_{p+1}$ 的数量。而插入到末尾也不会造成贡献。有 $j-1$ 个 $a_p>a_{p+1}$ 和 $1$ 个末尾共 $j$ 个位置，故有：
```cpp
f[i][j] += f[i-1][j]*j
```
- 而当插入的 $i$ 位于上述之外位置时，会造成 $1$ 的贡献，这样的位置有 $i-j $ 个（前 $i-1$ 个数加上首位和末尾共 $i$ 个空隙）故有：
```cpp
f[i][j+1] += f[i-1][j]*(i-j)
//适当变形一下喵~ 方便对其上面转移喵~
f[i][j] += f[i-1][j-1]*(i-j+1)//将j统一换成j-1
```
可初始化 $f[0][0]=1$，复杂度为 $O(n^2)$。
::::info[代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=3005;
const int mod=1e9+7;
int n,k,f[N][N];
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0); cout.tie(0);
    cin>>n>>k; f[0][0]=1;
    for(int i=1;i<=n;++i){
        for(int j=1;j<=k;++j){
            f[i][j]=(j)*f[i-1][j]%mod+(i-j+1)*f[i-1][j-1]%mod;
            f[i][j]%=mod;
        }
    }
    cout<<f[n][k];
    return 0;
}
```
::::

**子任务 4 [51 分]**

- $N \le 100\,000$ 听说是欧拉数，可惜本蒟蒻并不知道这是什么东西。于是头脑风暴了一番如何优化上述 $O(n^2)$ 的动态规划，发现光是状态数就已经达到了可怕的 $O(n^2)$，考虑不计算中间答案，直接计算结果。假设我们知道了 $g_k$ 为所有 $n$ 个数排列后 至多有 $k$ 个位置满足 $a_p>{a_p+1}$，那么我们便可以使用容斥原理进行二项容斥。
- 如何计算 $g_k$？我们可以将这 $n$ 个数字划分成 $k+1$ 个部分，每个部分确保其强制升序，那么每个部分内部是不存在 $a_p>a_{p+1}$ 的。而相邻的两个部分间可能存在 $a_p>a_{p+1}$，故这样计数能保证至多有 $k$ 个位置满足 $a_p>{a_p+1}$。由于组内强制升序，我们只需关注每个元素 $i$ 所在的集合即可。共有 $k+1$ 个集合，每个 $i$ 可以加入任意一个集合，集合可以为空，故总方案数可类比将 $n$ 个小球放入 $k+1$ 个有区别的盒子中，方案数为 $(k+1)^n$。而从 $n+1$ 个空位中选出 $k$ 个分割线（分割线定义为两个集合的间隙，保证 $>$ 只能在分割线处出现），方案数为 $C(n+1,k)$。将两式相乘即可得到 $g_k=C(n+1,k) \times (k+1)^n$。注意这里的 $g_k$ 可能有重复，这是后续容斥需要解决的。对于 $g_{k-1},g_{k-2}\dots$ 可将上式中的 $k$ 分别换为 $k-1,k-2\dots$ 计数也是简单的。
- 如何容斥？我们得到了 $g_{k},g_{k-1}$ 后，会发现 $g_k$ 中的 $k$ 个分割线，我们若只选出 $k-1$ 个进行保留，那么得到的方案就是在选择这些分割线的情况下，至多有 $k-1$ 个位置满足 $a_p>a_{p+1}$，这些是需要斥掉的方案，因为我们要留下的是恰好有 $k$ 个位置的方案。以此类推，可得出最后的 $ans$ 应满足下式:  
  $ans = g_k-g_{k-1}+g_{k-2}\dots$  
更形式化的，将 $g_k$ 带入化简，有:  
  $ans = \sum\limits_{d=0}^k {(-1)^d \times C(n+1,d) \times (k+1-d)^n}$  
注意这里的 $k$ 应对应题目中的 $k-1$，详见代码细节。
::::info[代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=1e5+5;
const int mod=1e9+7;
int n,k,fac[N],inv[N];
int ans;
int qpow(int a,int b){
    int res=1;
    while(b){
        if(b&1)res=res*a%mod;
        a=a*a%mod,b>>=1;
    }
    return res;
}

int C(int n,int m){
    if(n<0||m<0||n<m)return 0;
    return fac[n]*inv[m]%mod*inv[n-m]%mod;
}

signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0); cout.tie(0);
    cin>>n>>k;fac[0]=inv[0]=1;
    for(int i=1;i<=n+1;++i)
    fac[i]=fac[i-1]*i%mod;
    inv[n+1]=qpow(fac[n+1],mod-2);
    for(int i=n;i>=1;--i)
    inv[i]=inv[i+1]*(i+1)%mod;
    int sgn=-1; --k; //这里给k减1了喵~
    for(int d=0;d<=k;++d){
        sgn*=-1;
        ans=ans+sgn*C(n+1,d)%mod*qpow(k+1-d,n)%mod;
        ans=(ans%mod+mod)%mod;
    }
    cout<<ans;
    return 0;
}
```
