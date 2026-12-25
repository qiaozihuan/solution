模板题，写一篇题解加深印象。

我们令 $F(x)*G(x)=H(x)$，那么我们有 $H(x)=1$。

记 $f_S=[x^S]F(x)$，$g_S=[x^S]G(x)$，$h_S=[x^S]H(x)$。

由子集卷积的定义有 $h_S=\sum\limits_{i\cup j=S,i\cap j=\empty}f_ig_j$，而当且仅当 $S=\empty$ 时有  $h_S=1$，其余时候 $h_S=0$。

不妨将 $S=\empty$ 单独考虑，此时显然有 $h_S=f_Sg_S$，故此时 $g_S=\frac{1}{f_S}$。

其余情况有  $h_S=\sum\limits_{i\cup j=S,i\cap j=\empty}f_ig_j=0$，不妨将式子变形为 $\sum\limits_{i\subseteq S}g_if_{S/i}=0$。考虑将 $g_S$ 项单独拎到等式右边，有 $\sum\limits_{i\subset S}g_if_{S/i}=-g_Sf_\empty$。于是有递推 $g_S=-\frac{1}{f_\empty}\sum\limits_{i\subset S}g_if_{S/i}=-g_\empty\sum\limits_{i\subset S}g_if_{S/i}$。

这是一个半在线子集卷积形式。与传统子集卷积不同，这里的 $g_S$ 依赖之前转移的 $g_i$ 卷积。我们发现 $g_S$ 只会从 $|i|<|S|$ 的 $g_i$ 转移而来，于是我们考虑按集合大小从小到大转移，其余与传统子集卷积相同，这样卷积部分就处理完了。

至于前面乘的 $-g_\empty$，只需要每层卷积做完以后对当前层做一次 IFMT，把属于当前层的 $S$ 的 $g_S$ 乘上 $-g_\empty$ ，统计答案之后再做一次 FMT 回去即可。

时间复杂度 $O(n^22^n)$。

```cpp
#include<bits/stdc++.h>
#define pii pair<int,int>
#define fi first
#define se second
#define pb push_back
#define int long long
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
void write(int x,char xx)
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
#define N 22
#define mod 998244353
int qpow(int x,int y=mod-2)
{
	int num=1;
	while(y)
	{
		if(y&1) num=num*x%mod;
		y>>=1,x=x*x%mod;
	}
	return num;
}
int n,f[22][1<<N],g[22][1<<N],G[1<<N],pcnt[1<<N];
int lp(int x,int y){return x+y>=mod?x+y-mod:x+y;}
void pl(int &x,int y){x=lp(x,y);}
void fmt(int a[]){for(int j=0;j<n;j++) for(int i=0;i<(1<<n);i++) if(i>>j&1) pl(a[i],a[i^(1<<j)]);}
void ifmt(int a[]){for(int j=0;j<n;j++) for(int i=0;i<(1<<n);i++) if(i>>j&1) pl(a[i],mod-a[i^(1<<j)]);}
void solve()
{
	n=R;
	for(int i=1;i<(1<<n);i++) pcnt[i]=pcnt[i-(i&-i)]+1;
	for(int i=0;i<(1<<n);i++) f[pcnt[i]][i]=R;
	G[0]=g[0][0]=qpow(f[0][0]),fmt(g[0]);
	for(int i=1;i<=n;i++) fmt(f[i]);
	for(int k=1;k<=n;k++)
	{
		for(int j=0;j<k;j++) for(int i=0;i<(1<<n);i++) pl(g[k][i],g[j][i]*f[k-j][i]%mod);	
		ifmt(g[k]);
		for(int i=0;i<(1<<n);i++) if(pcnt[i]==k) g[k][i]=mod-g[k][i]*G[0]%mod,G[i]=g[k][i];
		fmt(g[k]);
	}
	for(int i=0;i<(1<<n);i++) write(G[i],' ');
	puts("");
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
