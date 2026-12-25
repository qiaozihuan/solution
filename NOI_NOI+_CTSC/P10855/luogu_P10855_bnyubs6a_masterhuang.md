推销[博客](https://www.cnblogs.com/HaHeHyt/p/17773631.html)！第 $20$ 篇。

记 $ans$ 表示最终答案。

$$
\begin{aligned}
ans&=\sum\limits_{i=1}^n\sum\limits_{j=i}^n (i,i\ \text{xor}\ j)^k
\\
&=\sum\limits_{i=1}^n\sum\limits_{d\mid i}d^k\sum\limits_{j=i}^n[(i,i\ \text{xor}\ j)=d]
\\
&=\sum\limits_{i=1}^n\sum\limits_{d\mid i}d^k\sum\limits_{j=i}^n\sum\limits_{dD\mid i,dD\mid i\ \text{xor}\ j,i\le j\le n}\mu(D)
\\
&=\sum\limits_{T=1}^n \left(\sum\limits_{d\mid T}d^k\mu(T/d)\right)\sum\limits_{T\mid i}\sum\limits_{j=i}^n[T\mid (i\ \text{xor}\ j)]
\end{aligned}
$$

此时注意到 $j\in[i,n],i\ \text{xor}\ j$ 显然能被分成 $\log$ 段区间，再加上调和级数的 $\ln$，后半部分的复杂度是 $O(n\ln n\log n)$。

至于 $f(T)=\sum\limits_{d\mid T}d^k\mu(T/d)$ 部分，为了避免 $\log k$ 的出现，可以线性筛 $O(n)$ 预处理 $1^k,2^k,\cdots ,n^k$。

此时前半部分计算的复杂度就是调和级数的 $O(n\ln n)$。

于是复杂度 $O(n\log^2 n)$，常数别写太劣就能过。

代码：

```cpp
#include<bits/stdc++.h>
#define LL long long
#define fr(x) freopen(#x".in","r",stdin);freopen(#x".out","w",stdout);
using namespace std;
const int N=2e5+5,mod=1e9+7;
int T,n,k,pr[N],mu[N],pw[N],s;bool v[N];
basic_string<int>d[N];
inline int md(int x){return x>=mod?x-mod:x;}
inline int ksm(int x,int p){int s=1;for(;p;(p&1)&&(s=1ll*s*x%mod),x=1ll*x*x%mod,p>>=1);return s;}
inline void init(int M)
{
    for(int i=2;i<=M;i++)
    {
        if(!v[i]) pr[++pr[0]]=i,mu[i]=-1;
        for(int j=1;j<=pr[0]&&i*pr[j]<=M;j++)
        {
            v[i*pr[j]]=1;if(i%pr[j]==0) break;
            mu[i*pr[j]]=-mu[i];
        }
    }mu[1]=1;
    for(int i=1;i<=M;i++) for(int j=i;j<=M;j+=i) d[j]+=i; 
}//预处理 mu 以及因子
inline void ipw(int M)
{
    pr[0]=0;
    for(int i=2;i<=M;i++)
    {
        if(!v[i]) pr[++pr[0]]=i,pw[i]=ksm(i,k);
        for(int j=1;j<=pr[0]&&i*pr[j]<=M;j++)
        {
            v[i*pr[j]]=1;pw[i*pr[j]]=1ll*pw[i]*pw[pr[j]]%mod;
            if(i%pr[j]==0) break;
        }
    }pw[1]=1;
}//O(nln k/ln n) 预处理 1^k,2^k,...,n^k
inline int get(int l,int r,int d){return r/d+1-((l>0)?(l-1)/d+1:0);}
void dfs(int l,int r,int L,int R,int x)
{
    if(L<=l&&r<=R)
    {
        int t=__lg((l^r)+1),y=(L^l)>>t<<t;
        s=md(s+get(y,y+(1<<t)-1,x)); return;
    }int mid=(l+r)>>1;
    if(L<=mid) dfs(l,mid,L,R,x);
    if(mid<R) dfs(mid+1,r,L,R,x);
}//拆成 log 段区间算后半部分贡献
int main()
{
    ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);cin>>T;init(N-5);
    while(T--)
    {
        cin>>n>>k;ipw(n);int ans=0,U=1<<(__lg(n)+1);
        for(int i=1;i<=n;i++)
        {
            int A=0;s=0;
            for(int j:d[i]) A=(A+1ll*pw[j]*(mod+mu[i/j]))%mod;//前半部分直接枚举
            for(int j=i;j<=n;j+=i) dfs(0,U-1,j,n,i);ans=(ans+1ll*A*s)%mod;//后半部分
        }cout<<ans<<"\n";
    }
    return 0;
}
```
