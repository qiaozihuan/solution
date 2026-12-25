## 前言
很早以前就看到的题，以为和 GT 考试差不多然后就被创飞了。

原本以为只能用生成函数的，后面才知道有个东西叫  border theory，算是初学第一次做题了。

广告：[『从入门到入土』串串学习笔记](https://www.luogu.com.cn/article/dv6dig1o)。
## 思路分析
暴力的想法，可以直接上矩阵，思路直接像 GT 考试一样写，那么复杂度是 $O(|s|^3n)$ 显然爆飞了。

可以很容易发现这题的重点肯定是在 $n$ 上了，比起 GT 考试小了许多。

直接上来考虑设计 dp。

我们设 $f_i$ 表示 $[i-|s|+1,i]$ 恰好为 $s$ 且这是 $s$ 第一次出现。

那么我们知道答案是 $\sum\limits_{i=|s|}^n f_i\cdot m^{n-i}$。

接着就是计算 $f_i$ 了，不难发现，我们先固定 $[i-|s|+1,i]$，那么剩下的部分直接乱填，方案数是 $m^{n-i-|s|}$。

接着考虑来去重。

1. $s$ 在 $[1,i-|s|]$ 出现过了。

   这样的出现显然是完整和目前新造这段不重的。

   方案数也很好数，即为 $\sum\limits_{j=0}^{i-|s|}f_j\cdot m^{i-|s|-j}$。

2. $s$ 在 $[i-|s+1|,i-1]$ 出现过了。

   这样就是前面的一段拼上 $s$ 的一段前缀成了一个新的 $s$。

   那这个前缀肯定是 $s$ 的一个 border。

   找到所有的 border $j$ 进行转移就行了。

   方案数就是 $\sum\limits_{j} f_{i-|s|+j}$。

border 的数量显然是能被卡到 $O(|s|)$ 的，所以复杂度是 $O(n|s|)$。

然后我们就知道现在要做的是什么了。

转化下题意。

现在就是给一个数组末尾加，然后对于一个位置 $i$ 给定 $n$ 个定值求这些 $i$ 减去这些定值的位置之和。

这东西看着就很不可做，但是这 $n$ 个定值之间有联系。

根据 border theory，我们知道这 $n$ 个定值可以划分为 $\log n$ 个等差数列。

考虑对于每个等差数列维护，直接做前缀和就可以做到 $O(n\log |s|)$。

也就是正常的前缀和是从 $-1$ 的位置转移，等差数列用 $-k$（其中 $k$ 为公差）转移即可。
## 代码
莫名的简单。

```cpp
#include<bits/stdc++.h>
#define ls (p<<1)
#define rs (ls|1)
#define mid ((l+r)>>1)
#define int long long
using namespace std;
const int N=2e5+10,V=1e6+10,M=21,INF=1e18,mod=998244353;
int n,m,k,tot,ans,nxt[N],f[N],s[N],a[M],l[M],r[M],g[N][M];
namespace Fast_IO
{
    static char buf[1000000],*paa=buf,*pd=buf,out[10000000];int length=0;
    #define getchar() paa==pd&&(pd=(paa=buf)+fread(buf,1,1000000,stdin),paa==pd)?EOF:*paa++
    inline int read()
    {
        int x(0),t(1);char fc(getchar());
        while(!isdigit(fc)){if(fc=='-') t=-1;fc=getchar();}
        while(isdigit(fc)) x=(x<<1)+(x<<3)+(fc^48),fc=getchar();
        return x*t;
    }
    inline void flush(){fwrite(out,1,length,stdout);length=0;}
    inline void put(char c){if(length==9999999) flush();out[length++]=c;}
    inline void put(string s){for(char c:s) put(c);}
    inline void print(int x)
    {
        if(x<0) put('-'),x=-x;
        if(x>9) print(x/10);
        put(x%10+'0');
    }
    inline bool chk(char c) { return !(c>='a'&&c<='z'||c>='A'&&c<='Z'||c>='0'&&c<='9'); }
    inline bool ck(char c) { return c!='\n'&&c!='\r'&&c!=-1&&c!=' '; }
    inline void rd(char s[],int&n)
    {
        s[++n]=getchar();
        while(chk(s[n])) s[n]=getchar();
        while(ck(s[n])) s[++n]=getchar();
        n--;
    }
}
using namespace Fast_IO;
inline int ksm(int x,int y,int mod)
{
    int res=1;
    while(y){if(y&1) res=res*x%mod;x=x*x%mod;y>>=1;}
    return res;
}
namespace KMP
{
	inline void kmp(int s[],int n,int nxt[])
	{
		for(int i=2,j=0;i<=n;i++)
		{
			while(j&&s[i]!=s[j+1]) j=nxt[j];
			if(s[i]==s[j+1]) j++;
			nxt[i]=j;
		}
	}
}
using namespace KMP;
inline void solve()
{
    n=read(),m=read();k=read();for(int i=1;i<=k;i++) s[i]=read();kmp(s,k,nxt);
	for(int i=nxt[k];i;i=nxt[i])
	{
		a[++tot]=i-nxt[i];r[tot]=k-i;
		while(nxt[i]&&i-nxt[i]==a[tot]) i=nxt[i];
		l[tot]=k-i;
	}
	for(int i=k,res=0,mul=1;i<=n;i++)
	{
		f[i]=(mul-res+mod)%mod;
		for(int j=1;j<=tot;j++)
		{
			if(i>=l[j]+a[j]) f[i]=(f[i]+g[i-l[j]-a[j]][j])%mod;
			f[i]=(f[i]-g[i-r[j]][j]+mod)%mod;
		}mul=mul*m%mod;res=(res*m%mod+f[i-k+1])%mod;
		for(int j=1;j<=tot;j++) g[i][j]=(g[i-a[j]][j]+f[i])%mod;
	}for(int i=n,mul=1;i>=k;i--) ans=(ans+f[i]*mul%mod)%mod,mul=mul*m%mod;
	print(ans*ksm(ksm(m,n,mod),mod-2,mod)%mod);
}
signed main()
{
    int T=1;
    // T=read();
    while(T--) solve();
    genshin:;flush();return 0;
}
```
