这个真比 C 简单吧。

看到这个数据范围肯定是考虑枚举 $x\in[l,r]$，然后算有多少个 $1\le i\le n$ 满足 $\forall 1\le j\le i,\gcd(\binom{i}{j},x)=1$。

我们先把 $x=1$ 特判掉，此时答案为 $n$。接下来考虑 $x\ge 2$。

套路地，先拆 $x$ 的质因子，对 $i$ 的限制转化为 $\forall 1\le j\le i,p\mid x,p\nmid\binom{i}{j}$。

我们先对单个 $p$ 考虑。看到组合数整除质数之类条件想到 Lucas 定理，即 $p\nmid \binom{i}{j}$ 当且仅当 $p$ 进制下 $i$ 的每一位均不小于 $j$ 的对应位置。你发现一个 $i$ 合法要对每一个不小于它的 $j$ 成立这个条件，这说明 $i$ 在 $p$ 进制下除了最高位均为 $p-1$，否则不合法。也即合法的 $i$ 满足 $i+1=a\times p^k,a\le p$。

于是你会处理 $x$ 只有一个质因数 $p$ 的情况了，你枚举指数 $k$ 之后可以简单计算，复杂度 $\log_pn$。

接下来考虑多个质因数的情况，不妨设质因数分别为 $p_1<p_2<...<p_m$，一个 $i$ 合法当且仅当 $i+1=a_1\times p_1^{k_1}=a_2\times p_2^{k_2}=...=a_n\times p_m^{k_m},a_1\le p_1,a_2\le p_2,...,a_m\le p_m$。不妨先考察 $p_1,p_2$ 的限制，你发现由于质因数互质，你必须有 $p_2^{k_2}\mid a_1$，这个限制很奇怪，因为如果 $k_2\neq 0$，那么有 $a_1\ge p_2^{k_2}\ge p_2>p_1$，这与我们 $a\le p_1$ 的要求矛盾。于是你发现必须有 $k_2=k_3=...=k_m=0$，而此时 $i+1=a_2\le p_2$，于是你发现多个质因数的情况相当于有上界的一个质因数情况。可以类似一个质因数的情况处理。

我们设 $f(p,n)$ 表示 $[1,n]$ 有多少个 $i$ 满足 $i+1=a\times p^k,a\le p$。那么对于一个 $x$，若他只有一个质因数 $p$，答案即为 $f(p,n)$。若他有多于一个质因数 $p_1,p_2,...,p_m$，答案即为 $f(p_1,p_2+1)$。

实现上，线性筛维护每个数的最小质因数及除了这个质因数剩下的数。枚举 $x$ 算对应的 $f$ 即可。

```cpp
#include<bits/stdc++.h>
#define pii pair<int,int>
#define fi first
#define se second
#define pb push_back
#define ll long long
#define gc getchar
//char buf[1<<20],*p1,*p2;
//#define gc() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<20,stdin),p1==p2)?EOF:*p1++)
#define R read()
using namespace std;
int read()
{
    int x=0,f=1;
    char c=gc();
    while(c>'9'||c<'0'){if(c=='-') f=-1;c=gc();}
    while(c>='0'&&c<='9') x=(x<<1)+(x<<3)+c-48,c=gc();
    return x*f;
}
void write(ll x,char xx)
{
    static int st[35],top=0;
    if(x<0){x=-x;putchar('-');}
    do
    {
        st[top++]=x%10,x/=10;
    }while(x);
    while(top) putchar(st[--top]+48);
    putchar(xx);
}
#define N 50000010
int n,l,r;
ll ans;
vector<int>p;
int sl[N],nxt[N];
void init(int n)
{
    sl[1]=nxt[1]=1;
    for(int i=2;i<=n;i++)
    {
        if(!sl[i]) sl[i]=i,nxt[i]=1,p.pb(i);
        for(int j:p)
        {
            if(i*j>n) break;
            sl[i*j]=j,nxt[i*j]=(i%j==0?nxt[i]:i);
            if(i%j==0) break;
        }
    }
}
ll calc(ll x,ll n)
{
    ll su=0;
    for(ll j=1;j<=n;j*=x) su+=(x*j<=n?x:n/j)-1;
    return max(0ll,su);
}
void solve()
{
    n=R,l=R,r=R,init(r);
    for(int i=l,x,s;i<=r;i++)
    {
        if(i==1) {ans+=n;continue;}
        s=sl[i],x=nxt[i],ans+=calc(s,x==1?n+1:min(sl[x],n+1));
    }
    write(ans,'\n');
}
int T=1;
signed main()
{
//	freopen(".in","r",stdin);
//	freopen(".out","w",stdout);
//	T=R;
    while(T--) solve();
    return 0;
}
```
