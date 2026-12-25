竞选最招笑选手之：不会 $O(n\log n)$ 判无解。

首先你肯定想怎么判无解（答案为 0），你设 $f_x$ 是 $x$ 前面第一个比他大的数的位置，$g_x$ 为 $\max_{a_i>a_x,i<x}f_i$，也就是说以 $x$ 为结尾的三元下降子序列的开头最右可以到哪里。那么我们有：

* $g_x\in[l,r],x\in [l,r]$ 则无解，因为在这个前缀里就无解了。
* $X=\max_{f_x\in [l,r],x\in [l,r]}p_x,Y=\min_{x\not \in [l,r]}p_x$，那么如果 $X>Y$ 说明无解。$X$ 的意义是前面的产生下降的点里 $p_x$ 最大的，如果还有比 $X$ 小的数没出现在 $[l,r]$ 说明肯定后面什么顺序都会因为这个爆。

第一个随便差分离线扫描线一下就好了。第二个的 $Y$ 也很简单，$X$ 的话一打眼发现是矩形最大值不太可做，但是你发现由于 $f_x<x$ 所以你限制只有 $l\le f_x,x\le r$，这样你就是一整个角的最大值，你就可以扫描线了。然后就是 $O(n\log n)$。

进入正题，设 $L=\max_{i\in [l,r]}p_i$ 表示剩下的数比他小的都要按顺序排不然就会产生三元下降子序列。那么设 $X=L-(r-l+1)$ 表示会受到这个限制的元素个数，$Y=n-L$ 表示不会受到这个限制的元素个数，我们要做的就是计数“总共 $X+Y$ 个元素要任意排列成没有三元下降子序列的样子并且最小的 $X$ 个数必须顺序排列”的方案数。

额不如先想一想 $X=0$ 怎么做，一个显然的思路就是你从 1 到 $n$ 插入，设 $f_{x,y}$ 表示你已经插入了 $x$ 个数，逆序对开头最大是 $y$。那么你考虑插入到哪里：

1. 插入到第 $[0,y)$ 个位置后面：直接产生下降三元组，不合法。
2. 插入到第 $[y,x)$ 个位置后面，不妨设为 $p$：转移到 $f_{x+1,p+1}$，系数 1。
3. 插入到最后，没有产生新的逆序对，转移到 $f_{x+1,y}$，系数 1。

那么显然能看出来 $f_{x,y}\to f_{x+1,[y,x]},x>y$。那么我们至少有一个能看的 dp 了。

仔细看一下发现这不是弱智走格子问题吗？显然这是从 $(1,0)$ 走到 $(Y,?)$ 的方案数之和，也就是从 $(1,0)$ 走到 $(Y+1,Y)$ 的方案数，不能碰到直线 $y=x$。

看看有了 $X$ 怎么办，那我们从 $f_{X,0}=1$ 作为初始状态开始转移就好了。也就是 $(X+1,0)\to (X+Y+1,X+Y)$ 的方案数。随便做一下反射容斥得到答案是 $\binom{X+2Y}{Y}-\binom{X+2Y}{Y-1}$。

[Link.](https://www.luogu.com.cn/record/282900660)

```cpp
#include<bits/stdc++.h>
#define int long long
#define endl '\n'
using namespace std;
const int mod=1e9+7,inf=0x3f3f3f3f3f3f3f3f;
const int N=3e5+10,M=2e5+10;
mt19937 rnd(time(0));

int jc[N<<1],invj[N<<1];
int fp(int x,int p)
{
	int ans=1;
	while(p)
	{
		if(p&1)ans=ans*x%mod;
		x=x*x%mod;p>>=1;
	}return ans;
}
void init()
{
	int n=6e5;jc[0]=1;
	for ( int i = 1 ; i <= n ; i++ )jc[i]=jc[i-1]*i%mod;
	invj[n]=fp(jc[n],mod-2);
	for ( int i = n ; i ; i-- )invj[i-1]=invj[i]*i%mod;
}
int C(int n,int m)
{
	if(n<0||m<0||n<m)return 0;
	return jc[n]*invj[m]%mod*invj[n-m]%mod;
}

int n,m,p[N],ans[N],f[N],g[N],pp[N];
struct Q{
	int l,r,id;
}q[N];
int maxp[N],cntg[N];

vector<Q>vecQ[N<<2];
namespace SGT{
	int mx[N<<2];
	void upd(int x,int p,int v,int lf=1,int rt=n)
	{
		if(p<1||p>n)return;
		if(lf==rt)return mx[x]=v,void();
		int mid=(lf+rt)/2;
		if(p<=mid)upd(x<<1,p,v,lf,mid);
		else upd(x<<1|1,p,v,mid+1,rt);
		mx[x]=max(mx[x<<1],mx[x<<1|1]);
	}
	int calc(int x,int l,int r,int lf=1,int rt=n)
	{
		if(l<=lf&&rt<=r)return mx[x];
		if(rt<l||r<lf)return 0;
		int mid=(lf+rt)/2;
		return max(calc(x<<1,l,r,lf,mid),calc(x<<1|1,l,r,mid+1,rt));
	}
}

void make(int x,int l,int r,Q q,int lf=1,int rt=n)
{
	if(l<=lf&&rt<=r)return vecQ[x].push_back(q),void();
	if(rt<l||r<lf)return;
	int mid=(lf+rt)/2;
	make(x<<1,l,r,q,lf,mid),make(x<<1|1,l,r,q,mid+1,rt);
}

namespace BIT{
	int t[N];
	int lowbit(int x){return x&(-x);}
	void upd(int x,int v){for ( int i = x ; i <= n ; i+=lowbit(i) )t[i]+=v;}
	int calc(int x,int ans=0){for ( int i = x ; i ; i-=lowbit(i) )ans+=t[i];return ans;}
}

void solve(int x,int l,int r)
{
	
	for ( int i = l ; i <= r ; i++ )SGT::upd(1,f[i],p[i]);
	for ( auto [l,r,id]:vecQ[x] )maxp[id]=max(maxp[id],SGT::calc(1,l,r));
	for ( int i = l ; i <= r ; i++ )SGT::upd(1,f[i],0);
	
	if(l==r)return;
	
	int mid=(l+r)/2;solve(x<<1,l,mid),solve(x<<1|1,mid+1,r);
}

vector<Q>vec[N];

struct Anaxa{int l,r,id,op;};
vector<Anaxa>vec0[N];

signed main()
{
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	cin >> n;init();
	for ( int i = 1 ; i <= n ; i++ )cin >> p[i];
	for ( int i = 1 ; i <= n ; i++ )pp[p[i]]=i;
	
	for ( int i = 1 ; i <= n ; i++ )
	{
		f[i]=SGT::calc(1,p[i]+1,n);
		SGT::upd(1,p[i],i);
	}
	for ( int i = 1 ; i <= n ; i++ )SGT::upd(1,i,0);
	
	for ( int i = 1 ; i <= n ; i++ )
	{
		g[i]=SGT::calc(1,p[i]+1,n);
		SGT::upd(1,p[i],f[i]);
	}
	for ( int i = 1 ; i <= n ; i++ )SGT::upd(1,i,0);
	
//	cerr << "f:\n";
//	for ( int i = 1 ; i <= n ; i++ )cerr << f[i] << " ";
//	cerr << endl;
//	cerr << "g:\n";
//	for ( int i = 1 ; i <= n ; i++ )cerr << g[i] << " ";
//	cerr << endl;
	
	cin >> m; 
	for ( int i = 1 ; i <= m ; i++ )
	{
		cin >> q[i].l >> q[i].r,q[i].id=i;
		vec[q[i].r].push_back(q[i]);
		vec0[q[i].r].push_back({q[i].l,q[i].r,q[i].id,1});
		vec0[q[i].l-1].push_back({q[i].l,q[i].r,q[i].id,-1});
	}
	
	for ( int i = 1 ; i <= n ; i++ )
	{
		if(g[i])BIT::upd(g[i],1);
		for ( auto [l,r,id,op]:vec0[i] )
			cntg[id]+=op*(BIT::calc(r)-BIT::calc(l-1));
			
		SGT::upd(1,f[i],p[i]);
		for ( auto [l,r,id]:vec[i] )
			maxp[id]=SGT::calc(1,l,r);
		vec[i].clear();
	}
	memset(BIT::t,0,sizeof(BIT::t));
	
//	cerr << "cntg:\n";
//	for ( int i = 1 ; i <= m ; i++ )cerr << cntg[i] << " ";
//	cerr << endl;
//	cerr << "maxp:\n";
//	for ( int i = 1 ; i <= m ; i++ )cerr << maxp[i] << " ";
//	cerr << endl;
	
	for ( int i = 1 ; i <= m ; i++ )
		if(cntg[i])ans[i]=-1;
		else vec[maxp[i]].push_back(q[i]);
	for ( int i = 1 ; i <= n ; i++ )
	{
		BIT::upd(pp[i],1);
		for ( auto [l,r,id]:vec[i] )
			if(BIT::calc(r)-BIT::calc(l-1)!=i)ans[id]=-1;
	}
	
	for ( int i = 1 ; i <= n ; i++ )SGT::upd(1,i,p[i]);
	for ( int i = 1 ; i <= m ; i++ )
		if(ans[i]!=-1)
		{
			maxp[i]=SGT::calc(1,q[i].l,q[i].r);
			int x=maxp[i]-(q[i].r-q[i].l+1);
			int y=n-maxp[i];
			ans[i]=(C(x+y+y,y)-C(x+y+y,y-1)+mod)%mod;
//			cerr << i << " " << x << " " << y << " " << val << endl;
		}
	
	for ( int i = 1 ; i <= m ; i++ )
		if(ans[i]==-1)cout << "0\n";
		else cout << ans[i] << endl;
	return 0;
}

```
