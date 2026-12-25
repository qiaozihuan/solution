扫描线一下就没了，感觉自己模拟赛只会 $O(n^2\log n)$ 菜完了。

## 做法
考虑扫描第二维，维护第一维，因为它的限制是一个前缀，第一维限制是一个区间。

考虑已经处理完高度 $<H$ 的点，目前计算这些点的答案相当于是钦定第二维限制是 $<H$，扫描线过程中计算即可。

判断第一维 $[l,r]$ 是否不包含所有颜色并找到点数最大的合法区间是困难的。但在钦定某种颜色不选后，会将第一维切割成若干连续段。这些连续段是所有第一维的极大情况。

考虑当前处理到一个点 $(x,y,c)$，满足 $y=H$。在按颜色 $c$ 划分第一维后形成的若干连续段中，找到 $x$ 所在的那一个。

![](https://cdn.luogu.com.cn/upload/image_hosting/7yu49f14.webp)

如图，以 $a,b$ 作为断点的区间 $[x_a+1,x_b-1]$，这是第一维的限制。$(x,y,c)$ 的 $y$（也就是 $H$），作为第二维的限制。蓝色区间就是此时考虑更新答案的区间，该区间中显然不包含其它颜色 $c$ 的点。如果 $(x,y,c)$ 恰好在一个同色点的正上方，那么该点就不存在其对应的连续段，不需要计算。

对每种颜色维护一个`set`用来快速查询 $a,b$，在扫描线的过程中计算可以直接查询 $[x_a+1,x_b-1]$，因为高度超过的还没有统计。多个同高度的节点，处理完对答案贡献的区间后再来维护第一维。

最后考虑没有 $H$ 限制的情况，在处理完所有的点后对每个颜色维护的`set`相邻两个作为断点查询即可。

第一维的维护需要支持单点加 $1$，区间和。直接树状数组即可。开始的时候再离散化一下坐标，复杂度 $O(n\log n)$。

## 代码
::::success[Accepted code]
```cpp
#include<bits/stdc++.h>
using namespace std;
//#define int long long
const int N=2e5+10;

struct S{
	int x,y,c;
}f[N];
int n,m;
bool cmp(S x,S y)
{
	return x.y<y.y;
}

unordered_map<int,int>mp;
unordered_map<int,int>mpp;
int tim=0,len;
struct Seg{
	struct S{
		int l,r,sum;
	}tree[N*4];
	void build(int root,int l,int r)
	{
		tree[root].l=l,tree[root].r=r;
		tree[root].sum=0;
		if(l==r)return ;
		int mid=(l+r)/2;
		build(root*2,l,mid);
		build(root*2+1,mid+1,r);
	} 
	void updata(int root,int p,int x)
	{
		if(tree[root].l==tree[root].r)
		{
			tree[root].sum+=x;
			return ;
		}
		int mid=(tree[root].l+tree[root].r)/2;
		if(p<=mid)updata(root*2,p,x);
		else updata(root*2+1,p,x);
		tree[root].sum=tree[root*2].sum+tree[root*2+1].sum;
	}
	int query(int root,int l,int r)
	{
		if(tree[root].l>=l&&tree[root].r<=r)return tree[root].sum;
		int res=0,mid=(tree[root].l+tree[root].r)/2;
		if(l<=mid)res+=query(root*2,l,r);
		if(r>mid)res+=query(root*2+1,l,r);
		return res; 
	}
}A;
set<int>G[N];//
void solve()
{
	mp.clear();
	vector<int>ys;
	vector<int>xs;
	cin>>n>>m;
	for(int i=1;i<=n;i++)
	{
		cin>>f[i].x>>f[i].y>>f[i].c;
		xs.push_back(f[i].x);
		ys.push_back(f[i].y);
	}
	sort(xs.begin(),xs.end());
	sort(ys.begin(),ys.end());
	xs.erase(unique(xs.begin(),xs.end()),xs.end());
	ys.erase(unique(ys.begin(),ys.end()),ys.end());
	tim=0;
	len=0;
	for(auto v:ys)mp[v]=++tim;
	for(auto v:xs)mpp[v]=++len;
	for(int i=1;i<=n;i++)
	{
		f[i].x=mpp[f[i].x];
		f[i].y=mp[f[i].y];
	}
	for(int i=1;i<=m;i++)
	{
		G[i].clear();
		G[i].insert(0);
		G[i].insert(len+1);
	}
	sort(f+1,f+n+1,cmp);
	A.build(1,1,len);
	int ans=0;
	for(int i=1;i<=n;)
	{
		int nw=i;
		queue<int>q;
		while(nw<=n&&f[nw].y==f[i].y)
		{
			q.push(nw);
			int u=nw;
			auto p=G[f[u].c].lower_bound(f[u].x);
			int l=(*prev(p))+1;
			int r=(*p)-1;
			if(l<=r)ans=max(ans,A.query(1,l,r));
			nw++;
		}
		i=nw;
		while(q.size())
		{
			int nw=q.front();q.pop();
			G[f[nw].c].insert(f[nw].x);
			A.updata(1,f[nw].x,1);
		}
	}
	for(int u=1;u<=n;u++)
	{
		auto p=G[f[u].c].find(f[u].x);
		int l=(*prev(p))+1;
		int r=(*p)-1;
		ans=max(ans,A.query(1,l,r));
		l=(*p)+1;
		r=(*next(p))-1;
		ans=max(ans,A.query(1,l,r));
	}
	cout<<ans<<"\n";
}

signed main()
{
//	freopen("jewels.in","r",stdin);
//	freopen("jewels.out","w",stdout);
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
	int T;cin>>T;
	while(T--)solve();
    return 0;
}
```
::::
