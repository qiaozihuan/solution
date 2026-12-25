竟然还能写题解？？？

[弱化版](https://www.luogu.com.cn/problem/P3674)，没做过的建议先去做。

---

注：本文中 $V$ 指值域，并且复杂度中取 $n,m,V$ 同阶。

核心做法是莫队套 bitset。这样操作 $1$ 和操作 $2$ 就是好做的了：

- 操作 $1$ 直接利用 bitset 的位移，设 bitset 为 $f$，判断 `f&(f<<x)` 是否有 $1$ 即可。
- 操作 $2$ 开一个反过来的 bitset $g$（令 $f_x=g_{V-x}$），判断 `f&(g>>(V-x))` 中是否有 $1$ 即可。

这两个操作的复杂度总和是 $O(\frac{n^2}{w})$ 的。

对于操作 $3$，显然两个因数中较小的那个不超过 $\sqrt V$，于是枚举它（设为 $y$），判断是否同时满足 $y \mid x$ 与 $f_y=f_\frac{x}{y}=1$ 即可。这部分是 $O(n \sqrt n)$ 的。

操作 $4$ 显然是最困难的。~~你猜猜弱化版为什么把它删了。~~

这里考虑**根号分治**。

对于 $x>\sqrt V$ 的情况，枚举所有不超过 $V$ 的 $x$ 的倍数（设为 $y$），直接判断是否满足 $f_y=f_\frac{y}{x}=1$。这部分是 $O(n \sqrt n)$ 的。

对于 $x\le\sqrt V$ 的情况，考虑与莫队分开计算答案。

枚举 $x$，扫一遍整个序列，并维护两个数组 $p,mx$，扫到 $i$ 时 $p_y=j$ 表示 $i$ 之前（包括 $i$）$y$ 最晚出现的位置，$mx_i=j$ 表示 $i$ 作为右端点时，左端点最右在 $j$ 时答案为存在。

那么，扫到 $i$ 时，首先令 $p_{a_i}\gets i$，之后令 $mx_i\gets\max(mx_{i-1},p_{x\times a_i}[x\times a_i\le V],p_\frac{a_i}{x}[x \mid a_i])$ 即可。

之后遍历所有 $x$ 与我们枚举的 $x$ 相同的询问，判断是否满足 $l \le mx_r$ 即可。

这部分 $x$ 有 $O(\sqrt n)$ 种，每种需要扫一遍整个序列，所以复杂度 $O(n \sqrt n)$。

莫队本身的复杂度显然是是 $O(n \sqrt n)$，所以总复杂度 $O(\frac{n^2}{w}+n\sqrt n)$。
:::success[code]
```
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define fi first
#define se second
#define pii pair<int,int>
#define lowbit(x) ((x)&(-(x)))
#define popc(x) __builtin_popcountll(x)
#define ctz(x) __builtin_ctzll(x)
#define clz(x) __builtin_clzll(x)
#define double long double
#define sqrt(x) sqrtl(x)
#define cbrt(x) cbrtl(x)
#define pow(x,y) powl(x,y)
const int N=1e5+10,mod=1e9+7;
const int V=1e5,bl=sqrt(1e5);
struct qry
{
	int op,l,r,x,id;
}q[N];
vector<qry>fq[bl+10];
int c=0;
bool cmp(qry x,qry y)
{
	if(x.l/bl!=y.l/bl) return x.l/bl<y.l/bl;
	return ((x.l/bl)&1?x.r>y.r:x.r<y.r);
}
bitset<N>f,g,ans;
int n,m;
int a[N],s[N];
int pre[N],ml[N];
int L=1,R=0;
void add(int x)
{
	if(!s[a[x]]) f[a[x]]=g[V-a[x]]=1;
	s[a[x]]++;
}
void del(int x)
{
	s[a[x]]--;
	if(!s[a[x]]) f[a[x]]=g[V-a[x]]=0;
}
signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n>>m;
	for(int i=1;i<=n;i++) cin>>a[i];
	for(int i=1;i<=m;i++) cin>>q[i].op>>q[i].l>>q[i].r>>q[i].x,q[i].id=i;
	sort(q+1,q+m+1,cmp);
	for(int i=1;i<=m;i++)
	{
		while(L>q[i].l) add(--L);
		while(R<q[i].r) add(++R);
		while(L<q[i].l) del(L++);
		while(R>q[i].r) del(R--);
		if(q[i].op==1) ans[q[i].id]=(f&(f<<q[i].x)).any();
		else if(q[i].op==2) ans[q[i].id]=(f&(g>>(V-q[i].x))).any();
		else if(q[i].op==3)
		{
			for(int j=1;j*j<=q[i].x;j++) if(q[i].x%j==0&&f[j]&&f[q[i].x/j])
			{
				ans[q[i].id]=1;
				break;
			}
		}
		else if(q[i].op==4&&q[i].x>bl)
		{
			for(int j=1;j*q[i].x<=V;j++) if(f[j]&&f[j*q[i].x])
			{
				ans[q[i].id]=1;
				break;
			}
		}
	}
	for(int i=1;i<=m;i++) if(q[i].op==4&&q[i].x<=bl) fq[q[i].x].push_back(q[i]);
	for(int x=1;x<=bl;x++)
	{
		if(!fq[x].size()) continue;
		memset(pre,0,sizeof(pre));
		memset(ml,0,sizeof(ml));
		int lp=0;
		for(int i=1;i<=n;i++)
		{
			int y=a[i];
			pre[y]=i;
			if(x*y<=V) lp=max(lp,pre[x*y]);
			if(y%x==0) lp=max(lp,pre[y/x]);
			ml[i]=lp;
		}
		for(auto v:fq[x]) ans[v.id]=(v.l<=ml[v.r]);
	}
	for(int i=1;i<=m;i++) cout<<(ans[i]?"yuno":"yumi")<<'\n';
	return 0;
}
```
:::
