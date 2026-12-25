构造题喵。

![](https://cdn.luogu.com.cn/upload/image_hosting/3nrv1iz8.webp)

---

令 $k=\lfloor\log_2n\rfloor$。

首先特判 $n=2$ 或 $3$，这种情况显然只能是一条链且根是端点。同时，$x\ge2^{k+1}$ 的时候显然无解。

还有一种情况是 $n$ 是 $2$ 的幂，这种情况 $x<n$ 无解，因为对于 $i\le n$ 只有 $n$ 满足 $i\wedge n\ne 0$，而必定至少有一条叶子到根的链经过 $n$，该条链上的异或和 $\ge n$。

其它情况一定有解，使用下面的构造证明。

不妨构造这样的一种图：
```plain
    o 根
    |
   ...
    |
    o
   / \
 ...  ...
 /     \
o       o
```
也就是根引出一条链，在一个结点处分叉后引出两条链。特别地，顶上的那条链可能只有一个点，也就是在根直接分叉。

很明显，叶子有两个，所以它们两个到根结点的路径上所有点的异或和再异或起来应该是 $0$。两边异或上 $\bigoplus\limits_{i=1}^n i$，由于根到分叉点的路径上的值前面出现了两次，因此根到分叉点路径上点的异或和为 $\bigoplus\limits_{i=1}^n i$。

而 $\bigoplus\limits_{i=1}^n i$ 这个东西和 $n\bmod 4$ 有关，因此分开构造。
## $n\equiv 1\pmod 4$
此时 $\bigoplus\limits_{i=1}^n i=1$。因此不妨以 $1$ 同时为根和分叉点。

令 $y=x\oplus 1$，也就是分叉点到叶子的链上的异或和（不含分叉点）。容易发现 $y<2^{k+1}$。

对于 $y=0$，构造一条链；对于 $y=1$，令 $2$ 连向 $3$，$3$ 连向 $1$；对于其它 $y<2^k$，令 $x$ 直接连向 $1$；对于 $y\ge 2^k$，令 $y\oplus 2^k$ 连向 $2^k$，$2^k$ 连向 $1$。

剩下的点顺次连成一条链，开头的点连向 $1$。
## $n\equiv 2\pmod 4$
此时 $\bigoplus\limits_{i=1}^n i=n+1=n\oplus 1$。因此不妨以 $n$ 为根，$1$ 为分叉点，且 $1$ 连向 $n$。

令 $y=x\oplus n\oplus 1$，也就是分叉点到叶子的链上的异或和（不含分叉点）。容易发现 $y<2^{k+1}$。

对于 $y=0$，构造一条链；对于 $y=1$，令 $2$ 连向 $3$，$3$ 连向 $1$；对于其它 $y<2^k$，令 $x$ 直接连向 $1$；对于 $y\ge 2^k$，令 $y\oplus 2^k$ 连向 $2^k$，$2^k$ 连向 $1$。

剩下的点顺次连成一条链，开头的点连向 $1$。
## $n\equiv 3\pmod 4$
此时 $\bigoplus\limits_{i=1}^n i=0$。因此不妨以 $2$ 为根，$1$ 为分叉点，且 $1$ 连向 $3$，$3$ 连向 $2$。

令 $y=x$，也就是分叉点到叶子的链上的异或和（不含分叉点）。容易发现 $y<2^{k+1}$。

对于 $y=0$，构造一条链；对于 $y=1,2,3$，令 $2^k+y$ 连向 $2^k$，$2^k$ 连向 $1$；对于其它 $y<2^k$，令 $x$ 直接连向 $1$；对于 $y\ge 2^k$，令 $y\oplus 2^k$ 连向 $2^k$，$2^k$ 连向 $1$。

剩下的点顺次连成一条链，开头的点连向 $1$。
## $n\equiv 0\pmod 4$
此时 $\bigoplus\limits_{i=1}^n i=n$。因此不妨以 $n$ 同时为根和分叉点。

令 $y=x\oplus n$，也就是分叉点到叶子的链上的异或和（不含分叉点）。容易发现 $y<2^{k+1}$。

对于 $y=0$，构造一条链；对于 $y<2^k$，令 $x$ 直接连向 $n$；对于 $y\ge 2^k$，令 $y\oplus 2^k$ 连向 $2^k$，$2^k$ 连向 $n$。

剩下的点顺次连成一条链，开头的点连向 $n$。

---

## 关于实现

发现下面更短的一条链最多两个点，于是可以枚举一个点是什么，另一个点就是确定的，判断是否合法即可。
:::success[code]
```
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define ui unsigned int
#define i128 __int128_t
#define u128 __uint128_t
#define i16 short
#define u16 unsigned i16
#define fi first
#define se second
#define pii pair<int,int>
#define lowbit(x) ((x)&(-(x)))
#ifdef int
#define i32 signed
#define u32 unsigned
#define inf (int)(1e18)
#define popc(x) __builtin_popcountll(x)
#define ctz(x) __builtin_ctzll(x)
#define clz(x) __builtin_clzll(x)
#else
#define ll long long
#define ull unsigned ll
#define inf (int)(1e9)
#define infl (int)(1e18)
#define popc(x) __builtin_popcount(x)
#define ctz(x) __builtin_ctz(x)
#define clz(x) __builtin_clz(x)
#define popcl(x) __builtin_popcountll(x)
#define ctzl(x) __builtin_ctzll(x)
#define clzl(x) __builtin_clzll(x)
#define pll pair<ll,ll>
#endif
#define double long double
#define sqrt(x) sqrtl(x)
#define cbrt(x) cbrtl(x)
#define pow(x,y) powl(x,y)
#define sin(x) sinl(x)
#define cos(x) cosl(x)
#define tan(x) tanl(x)
#define push emplace
#define pb emplace_back
#define pf emplace_front
#define ppb pop_back
#define ppf pop_front
const int N=1e5+10,mod=1e9+7;
int fa[N];
void solve()
{
	int n,x;
	cin>>n>>x;
	if(x>=(1<<__lg(n)+1)||(n==(1<<__lg(n))&&x<n))
	{
		cout<<"No\n";
		return;
	}
	if(n==2)
	{
		if(x!=3) cout<<"No\n";
		else cout<<"Yes\n0 1\n";
		return;
	}
	if(n==3)
	{
		if(x!=0) cout<<"No\n";
		else cout<<"Yes\n0 1 2\n";
		return;
	}
	memset(fa,-1,sizeof(fa));
	if(n%4==1)
	{
		fa[1]=0;
		int y=(x^1);
		if(y<=n&&fa[y]==-1) fa[y]=1;//隐式处理：y=0 的时候会构造链
		else for(int i=1;i<=n;i++) if(fa[i]==-1&&(y^i)<=n&&fa[y^i]==-1)
		{
			fa[i]=1,fa[(y^i)]=i;
			break;
		}
		int prec=1;
		for(int i=1;i<=n;i++) if(fa[i]==-1) fa[i]=prec,prec=i;
	}
	if(n%4==2)
	{
		fa[n]=0,fa[1]=n;
		int y=(x^n^1);
		if(y<=n&&fa[y]==-1) fa[y]=1;
		else for(int i=1;i<=n;i++) if(fa[i]==-1&&(y^i)<=n&&fa[y^i]==-1)
		{
			fa[i]=1,fa[(y^i)]=i;
			break;
		}
		int prec=1;
		for(int i=1;i<=n;i++) if(fa[i]==-1) fa[i]=prec,prec=i;
	}
	if(n%4==3)
	{
		fa[2]=0,fa[3]=2,fa[1]=3;
		int y=x;
		if(y<=n&&fa[y]==-1) fa[y]=1;
		else for(int i=1;i<=n;i++) if(fa[i]==-1&&(y^i)<=n&&fa[y^i]==-1)
		{
			fa[i]=1,fa[(y^i)]=i;
			break;
		}
		int prec=1;
		for(int i=1;i<=n;i++) if(fa[i]==-1) fa[i]=prec,prec=i;
	}
	if(n%4==0)
	{
		fa[n]=0;
		int y=(x^n);
		if(y<=n&&fa[y]==-1) fa[y]=n;
		else for(int i=1;i<=n;i++) if(fa[i]==-1&&(y^i)<=n&&fa[y^i]==-1)
		{
			fa[i]=n,fa[(y^i)]=i;
			break;
		}
		int prec=n;
		for(int i=1;i<=n;i++) if(fa[i]==-1) fa[i]=prec,prec=i;
	}
	cout<<"Yes\n";
	for(int i=1;i<=n;i++) cout<<fa[i]<<" \n"[i==n];
}
signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	int t;
	cin>>t;
	while(t--) solve();
	return 0;
}
```
:::
