李超线段树好题。

前置知识：斜率优化，树状数组，李超线段树。

一个很基本的 dp 是令 $dp_i$ 表示将区间 $[1,i]$ 分割成若干段的最小成本。$p_i$ 表示区间 $[1,i]$ 的和。

对于所有 $1\leq j<i$ 且 $m_j<m_i$ ： 

$$dp_i=dp_j+(p_i-p_j-L)^2$$

显然暴力枚举不可取，考虑优化。

我们先忽略 $m$ 的限制条件，把这个转移式拆开得到 

$$dp_i-p_i^2+2p_iL-L^2=dp_j+2p_jL+p_j^2-2p_ip_j$$

注意到柿子里有且仅有一项同时包含 $i$ 和 $j$ 的项，尝试斜率优化，$y$ 就是等号左边的柿子， $b$ 是 $2p_ip_j$ 之前的一大坨，斜率是 $-2p_j$。

如果只是斜率优化这道题评不到紫，所以考虑如何将 $m$ 的限制条件加进来。

一种做法是开 $n$ 棵李超树，每次计算完 $dp_i$ 在 $m_i$ 插入一条线段，查询时直接遍历 $[1,m_i-1]$ 的所有李超树求最小值，但这样每次操作复杂度是 $O(n\log n)$ 的，甚至比不优化还慢。

注意到操作只有单点修改和前缀查询，符合树状数组支持的功能。因此可以用树状数组表示每个李超树。详细来讲，树状数组位置 $i$ 存的是 $m_i\in [i,i+\operatorname{lowbit}(i)-1]$ 的所有线段，这样更新位置 $j$ 时只需更新包含 $j$ 的树。查询就是对所有构成这个前缀的李超树取最小值即可。两种操作时间复杂度都为 $O(\log^2n)$。总时间复杂度为 $O(n\log^2n)$。

李超树要用动态开点和离散化，每次插入一条线段最多插入 $\log^2 n$ 个节点，最坏情况为 280 个左右，一共插入 $n$ 条线段，也就是 $2.8\times 10^7$ 个节点，每个节点占 12 个字节（存储左右儿子和线段编号），总空间为 350MB 左右，可以通过。

我比较懒所以几乎所有东西都开了 `__int128`

```cpp
#include<bits/stdc++.h>
#define ll __int128
#define lowbit(x) x&(-x)
using namespace std;
ll n,m,i,j,k,ans;
int cnt,tot,rt[100009];
ll dp[100009],a[100009],p[100009],b[100009],lsh[100009];
int N;
map<ll,bool> mp;
unordered_map<int,int> rev;
struct Line
{
	ll k,b;
	ll calc(ll x)
	{
		return k*x+b;
	}
}line[100009];
struct Tree
{
	int l,r,id;
	ll calc(ll x)
	{
		return line[id].k*x+line[id].b;
	}
}tree[28000009];
inline ll read()
{
	ll x=0;
	int f=1;
	char c=getchar();
	while(c<'0'||c>'9')
	{
		if(c=='-') f=-1;
		c=getchar();
	}
	while(c>='0'&&c<='9') x=x*10+c-'0',c=getchar();
	return x*f;
}
inline void write(ll x)
{
	if(x<0) putchar('-'),x=-x;
	if(x>9) write(x/10);
	putchar('0'+x%10);
}
void upd(int &x,int l,int r,int p)
{
	if(!x) x=++cnt;
	if(!tree[x].id)
	{
		tree[x].id=p;
		return;
	}
	int mid=l+r>>1;
	bool midc=(tree[x].calc(lsh[mid])>line[p].calc(lsh[mid]));
	bool lc=(tree[x].calc(lsh[l])>line[p].calc(lsh[l]));
	if(midc) swap(tree[x].id,p);
	if(l==r) return;
	if(midc^lc) upd(tree[x].l,l,mid,p);
	else upd(tree[x].r,mid+1,r,p);
}
ll query(int x,int l,int r,ll k)
{
	if(!x) return 1e18;
	int mid=l+r>>1;
	ll cur=tree[x].calc(lsh[k]);
	if(k<=mid) return min(cur,query(tree[x].l,l,mid,k));
	else return min(cur,query(tree[x].r,mid+1,r,k));
}
void ins(Line p,int x)
{
	line[++tot]=p;
	while(x<=n+1) upd(rt[x],1,N,tot),x+=lowbit(x);
}
ll get(ll k,ll x)
{
	x--;
	ll ret=1e18;
	while(x>0) ret=min(ret,query(rt[x],1,N,rev[k])),x-=lowbit(x);
	return ret;
} 
signed main()
{
	int _=1;
	// cin>>_;
	while(_--)
	{
		n=read(),m=read();
		for(i=1;i<=n;i++) p[i]=p[i-1]+read();
		for(i=1;i<=n;i++) b[i]=read()+1;
		for(i=1;i<=n;i++) mp[p[i]]=1;
		for(auto i:mp) lsh[++N]=i.first,rev[i.first]=N;
		ins({0,0},1);
		for(int i=1;i<=n;i++)
		{
			dp[i]=get(p[i],b[i])+p[i]*p[i]-2*p[i]*m+m*m;			
			ins({-2*p[i],dp[i]+p[i]*p[i]+2*p[i]*m},b[i]);
		}
		write(dp[n]);
	}
	return 0;
}
```
