## Solution
提供一个目前已知解法没有的做法。

首先这个题显然可以转化成给每个人分配一个时间 $t_i$，要求 $t_i$ 单调不降，最大化 $\sum{a_i + b_i t_i}$，然后你可选择其中一个前缀。

那么这个 $p$ 实际上就是对每个 $t_i$ 做出了一个上下界的限制，记为 $l_i$ 和 $r_i$，前缀的长度最短是 $\max{p_i}$，然后就可以扔掉 $p$ 的限制了。

再加上前面 $t_i$ 单调不降的限制，一个显然的思路是 dp，令 $dp_{i,j}$ 表示 $t_i = j$ 是的最优解，直接转移是 $O(n^2)$ 的。

考虑优化。直接上线段树维护这个东西不好刻画，考虑换维。

换维之后，我们考虑每一个时间有多少人被安抚，这样的话还是很抽象，我们考虑转化成有多少人在这之后被安抚。那么因为 $t_i$ 的单调性，每一层都是一段后缀，而且贡献就是这段后缀的 $b_i$ 之和，这样会好刻画很多。

此时再来考虑限制。上面我们所推得的 $l_i$ 和 $r_i$ 的限制，到这里就是对每一层的左端点做出了一个限制，记为 $ql_i$ 和 $qr_i$。此时我们考虑枚举所选的前缀，那么右端点就是固定的，假设是 $k$，每一层选的左端点是 $pos_i$，那么此时答案为
$$
\sum_{i = 1}^{k}{a_k} + \sum_{i = 1}^{k}{\sum_{j = pos_i}^{k}{b_j}}
$$
把 $a$ 和 $b$ 分别前缀和，右端点在 $k$ 是的答案就是
$$
a_k + \sum_{i = 1}^{k}{\max_{pos_i = ql_i}^{\min(k,qr_i)}{b_k - b_{pos_i - 1}}}
$$
到这里就出现问题了，不应该有 $pos_{i - 1} \le pos_i$ 吗，怎么 $pos$ 成独立选最优的了，其实是此时 $pos$ 的限制区间也是单调的，所以不存在前一个只能选后面的，后一个需要去选前面的才更优的情况。

那么剩下的就简单多了。对于 $[ql_i,qr_i]$ 完全在 $[1,k]$ 内的，直接记录左端点最优选择的总和，然后直接算出贡献。只有一部分在内的，可以选择贡献或不贡献，那么只取大于 $0$ 的部分即可。因为不完全包含的区间，一定具有包含关系，所以左端点的最优值一定是单调的，所以可以在线段树上二分找到位置，求区间和即可。线段树上的更新也类似，因为单调，所以可以找出一个需要修改的区间，直接区间覆盖即可。

时间复杂度 $O(n \log n)$。~~模考中人傻常熟大，被卡常了。~~

注意一个我错过的细节，如果 $p$ 中没有任何一个有效限制，那么 $k$ 可以取 $0$，即答案要对 $0$ 取 $\max$。
## AC Code
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define uni unsigned int
#define ull unsigned long long
#define lll __int128
#define ld long double
#define pb push_back
#define mk make_pair
#define ppcnt __builtin_popcount
bool ST;
const ll inf=0x3f3f3f3f3f3f3f3f;
ll read()
{
    ll k=0,f=1;char c=getchar();
    while(c<'0'||c>'9'){if(c=='-')f=-1;c=getchar();}
    while(c>='0'&&c<='9')k=k*10+c-'0',c=getchar();
    return k*f;
}
int St[100],Top;
void write(ll x)
{
    if(x==0){putchar('0');return;}
    if(x<0)putchar('-'),x=-x;
    Top=0;while(x)St[++Top]=x%10,x/=10;
    while(Top)putchar('0'+St[Top--]);
}
int n;
int p[1000010],l[1000010],r[1000010];
ll a[1000010],b[1000010];
int ql[1000010];
namespace Segtree
{
	#define ls(p) (p<<1)
	#define rs(p) (p<<1|1)
	struct Node
	{
		ll ma,sum,tag;
	}t[1000010<<2];
	void push_up(int p)
	{
		t[p].ma=max(t[ls(p)].ma,t[rs(p)].ma);
		t[p].sum=t[ls(p)].sum+t[rs(p)].sum;
	}
	void push_down(int p,int pl,int pr)
	{
		if(t[p].tag!=-inf)
		{
			int l=ls(p),r=rs(p),mid=(pl+pr)>>1;
			t[l].ma=t[r].ma=t[p].tag;
			t[l].tag=t[r].tag=t[p].tag;
			t[l].sum=t[p].tag*(mid-pl+1);
			t[r].sum=t[p].tag*(pr-mid);
			t[p].tag=-inf;
		}
	}
	void build(int p,int pl,int pr)
	{
		t[p].ma=t[p].sum=0;
		t[p].tag=-inf;
		if(pl==pr)return;
		int mid=(pl+pr)>>1;
		build(ls(p),pl,mid),build(rs(p),mid+1,pr);
	}
	void assign(int p,int pl,int pr,int l,int r,ll d)
	{
		if(l<=pl&&r>=pr)
		{
			t[p].ma=t[p].tag=d;
			t[p].sum=d*(pr-pl+1);
			return;
		}
		push_down(p,pl,pr);
		int mid=(pl+pr)>>1;
		if(l<=mid)assign(ls(p),pl,mid,l,r,d);
		if(r>mid)assign(rs(p),mid+1,pr,l,r,d);
		push_up(p);
	}
	ll querysum(int p,int pl,int pr,int l,int r)
	{
		if(l<=pl&&r>=pr)return t[p].sum;
		push_down(p,pl,pr);
		int mid=(pl+pr)>>1;
		ll res=0;
		if(l<=mid)res+=querysum(ls(p),pl,mid,l,r);
		if(r>mid)res+=querysum(rs(p),mid+1,pr,l,r);
		return res;
	}
	int query1(int p,int pl,int pr,int l,int r,ll d)
	{
		if(pl>r||pr<l||t[p].ma<=d)return -1;
		if(pl==pr)return pl;
		push_down(p,pl,pr);
		int mid=(pl+pr)>>1,res=query1(ls(p),pl,mid,l,r,d);
		if(res==-1)return query1(rs(p),mid+1,pr,l,r,d);
		else return res;
	}
	int query2(int p,int pl,int pr,int l,int r,ll d)
	{
		if(pl>r||pr<l||t[p].ma<d)return -1;
		if(pl==pr)return pl;
		push_down(p,pl,pr);
		int mid=(pl+pr)>>1,res=query2(ls(p),pl,mid,l,r,d);
		if(res==-1)return query2(rs(p),mid+1,pr,l,r,d);
		else return res;
	}
	#undef ls
	#undef rs
}using namespace Segtree;
bool ED;
int main()
{
    // freopen("carefree.in","r",stdin);
    // freopen("carefree.out","w",stdout);
    std::ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);
    n=read();
    for(int i=1;i<=n;++i)a[i]=a[i-1]+read(),b[i]=b[i-1]+read(),r[i]=i-1;
	int kmin=0;
	for(int i=1;i<=n;++i)
	{
		p[i]=read();
		if(p[i]==-1)continue;
		kmin=max(kmin,p[i]);
		r[p[i]]=min(r[p[i]],i-1);
		l[p[i]+1]=max(l[p[i]+1],i);
	}
	for(int i=2;i<=n;++i)l[i]=max(l[i],l[i-1]);
	for(int i=n-1;i>=1;--i)r[i]=min(r[i],r[i+1]);
	int V=r[n];
	for(int i=1,pos=0;i<=V;++i)
	{
		while(pos<=n&&l[pos]<i)++pos;
		ql[i]=pos;
	}
	build(1,1,V);
	ll ans=kmin==0?0:-inf,sum=0;
	int posl=0,posr=1;
	for(int k=1;k<=n;++k)
	{
		if(r[k]>posl)
		{
			assign(1,1,V,posl+1,r[k],b[k-1]);
			posl=r[k];
		}
		if(posr<=posl)
		{
			int pos=query1(1,1,V,posr,posl,b[k-1]);
			if(pos!=-1)assign(1,1,V,pos,posl,b[k-1]);
		}
		if(posr<=posl&&ql[posr]<=k)
		{
			int pos=posr;
			while(pos<=posl&&ql[pos]<=k)++pos;
			sum+=querysum(1,1,V,posr,pos-1);
			posr=pos;
		}
		ll res=a[k];
		res+=b[k]*(posr-1)-sum;
		if(posr<=posl)
		{
			int pos=query2(1,1,V,posr,posl,b[k]);
			if(pos==-1)pos=posl+1;
			if(pos>posr)res+=b[k]*(pos-posr)-querysum(1,1,V,posr,pos-1);
		}
		if(k>=kmin)ans=max(ans,res);
	}
	write(ans);
    cerr<<"\ntime used: "<<1.0*clock()/CLOCKS_PER_SEC*1000<<"ms\n";
    cerr<<"memory used: "<<abs(&ST-&ED)/1024.0/1024.0<<"mb";
    return 0;
}
```
