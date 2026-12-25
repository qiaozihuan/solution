把序列拍到二维平面上，$x$ 轴为时间维，$y$ 轴为序列维，相当于前缀最大值序列在修改操作中的一个个版本。考察时刻 $t$ 对 $x$ 做出的修改 $(t,x,v)$ 对整个二维平面的影响，设位置 $x$ 的下一次操作在时刻 $t^\prime$，那么这个操作等价于对矩形 $[t,t^\prime)[x,n]$ 的所有位置对 $v$ 进行 $\mathrm{chkmax}$，而这个修改对应的查询就是 $[1,t][1,x]$ 这个矩形的和，其意义是：时刻 $t$ 时 $[1,x]$ 每个位置前缀最大值的历史和。

如果扫描时间维就倒闭了，因为取 $\max$ 没有可差分性，在 $t$ 处的修改无法在 $t^\prime$ 处撤销。考虑**换维**，换成扫描序列维，也就是从下往上扫描这个二维平面，这下就好做了，因为修改全都是对序列维的一段后缀作用的，在时间维上体现为区间 $\mathrm{chkmax}$、查询区间**历史和**，用一棵维护历史和的吉司机线段树即可。从这里也可以窥见，原来的查询可以简单拓展成查询任意矩阵和，差分一下就好了。

关于历史和线段树当然有矩阵的写法，维护矩阵 $\begin{bmatrix}s_i & his_i & len\end{bmatrix}^{\mathsf{T}}$ 即可。如果只有区间加操作能够优化到 $3$ 个信息的半群。还有一个很方便、常数很小的技巧是把每个节点的历史和维护成一个关于时间戳 $t$ 的一次函数 $his_i=kt+b$，假设在时间 $t^\prime$ 时当前节点要 $+\Delta$，考察其对 $t$ 时刻的贡献，不难发现应为 $(t-t^\prime+1)\times \Delta$，即 $\Delta\times t+[(-t^\prime+1)\times \Delta]$。定义一次函数的加法为 $(k_1,b_1)+(k_2,b_2)=(k_1+k_2,b_1+b_2)$，这个操作相当于区间加 $(\Delta,(-t^\prime+1)\times \Delta)$，打标记实现即可。由于吉司机的本质就是区间加，与历史和的结合也是容易的。

时间复杂度 $O((n+q)\log n)$。不需要任何卡常即可轻松通过。

:::success[代码]
```cpp
#include <bits/stdc++.h>
#define psb push_back

using namespace std;

typedef long long ll; 
const int N = 1000005;
int n, Q; vector<pair<int,int>> event[N]; ll ans[N];

namespace sgt 
{
	const int TNT = (N<<2);
	struct line
	{
		ll k,b;
		line() { k=b=0; }
		line(ll _k,ll _b) : k(_k), b(_b) { }
		ll get(int x) { return k*x+b; }
	} I, sum[TNT], tag[TNT]; int ti;
	inline line operator + (line p,line q) { return line(p.k+q.k, p.b+q.b); }
	inline line operator * (line v,int lam) { return line(v.k*lam,v.b*lam); }
	int mn[TNT], se[TNT], mncnt[TNT];
	#define lc (u<<1)
	#define rc (u<<1|1)
	
	void pushup(int u) 
	{ 
		sum[u]=sum[lc]+sum[rc]; 
		if (mn[lc]<mn[rc]) mn[u]=mn[lc],mncnt[u]=mncnt[lc],se[u]=min(se[lc],mn[rc]);
		else if (mn[rc]<mn[lc]) mn[u]=mn[rc],mncnt[u]=mncnt[rc],se[u]=min(se[rc],mn[lc]);
		else mn[u]=mn[lc],mncnt[u]=mncnt[lc]+mncnt[rc],se[u]=min(se[lc],se[rc]);
	}
	void build(int u=1,int l=1,int r=Q) 
	{
		if (l==r) { mn[u]=0, se[u]=1e9, mncnt[u]=1; return; }
		int mid=(l+r)>>1; build(lc,l,mid), build(rc,mid+1,r), pushup(u); 
	}
	void push(int u,int to,line p)
	{
		if (to<=mn[u]) return;
		mn[u]=to, sum[u]=sum[u]+p*mncnt[u], tag[u]=tag[u]+p;
	}
	void pushdown(int u) { push(lc,mn[u],tag[u]),push(rc,mn[u],tag[u]),tag[u]=I; }
	void chkmax(int ql,int qr,int val,int u=1,int l=1,int r=Q)
	{
		if (val<=mn[u]) return;
		if (ql<=l && r<=qr && val<se[u]) 
		{
			int delta = val - mn[u];
			return push(u,val,line(delta,1ll*(-ti+1)*delta));
		}
		pushdown(u);
		int mid=(l+r)>>1;
		if (ql<=mid) chkmax(ql,qr,val,lc,l,mid);
		if (qr>mid) chkmax(ql,qr,val,rc,mid+1,r);
		pushup(u);
	}
	ll ask(int ql,int qr,int u=1,int l=1,int r=Q)
	{
		if (ql<=l && r<=qr) return sum[u].get(ti);
		pushdown(u); int mid=(l+r)>>1; ll res=0;
		if (ql<=mid) res+=ask(ql,qr,lc,l,mid);
		if (qr>mid) res+=ask(ql,qr,rc,mid+1,r);
		return res;
	}
} using namespace sgt;

int main()
{
	ios::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	
	cin >> n >> Q; 
	for (int i=1;i<=Q;i++) { int x,y; cin >> x >> y; event[x].psb({i,y}); }
	
	build(); 
	for (int i=1;i<=n;i++)
	{
		++ti;
		for (int j=0;j<event[i].size();j++)
		{
			auto [l,val]=event[i][j];
			int r=(j+1<event[i].size() ? event[i][j+1].first : Q+1)-1;
			//cout << l << " " << r << " " << val << "\n";
			chkmax(l,r,val);
		}
		for (int j=0;j<event[i].size();j++) 
		{
			int t=event[i][j].first; 
			ans[t] = ask(1,t);
		}
	}
	for (int i=1;i<=Q;i++) cout << ans[i] << "\n";
	
	return 0;
}
```
:::
