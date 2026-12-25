**[P6680 [CCO 2019] Marshmallow Molecules](https://www.luogu.com.cn/problem/P6680)**

我觉得这道题有点乱，所以我想给大家理理思路。

对于连边操作，为了避免重复计算以及方便做题，我们每次将小编号的点连向大编号的点。

首先，对于初始边，我们也是如此，但是我们要先建反边来计算答案。我们考虑从小到大枚举点的编号，令当前点为 $u$，则编号小于 $u$ 的点所连的边我们都已经计算完了，所以我们就枚举在点 $u$ 中建的反边所连接的点的编号，记为 $v$。则此时我们需要记录一个有关于 $v$ 的集合，表示与 $v$ 相连的点的编号，而我们只需要在此集合中找编号大于 $u$，并且与之连边即可。

我们考虑使用线段树合并来维护这一个集合，但是定义有所区别，表示当前连完所有边后在同一个连通块中的点。此连通块是依据已经枚举过的点之间**是否相连划分**的，并不是单纯的只要相连就为同一个连通块，同时还没有枚举过的大编号的点可以同时属于多个连通块（依据当前是否有小编号的点有与之相连的边），而我们枚举点的时候只要将这多个连通块合并即可，最后再在查询当前连通块中编号在 $[u+1,n]$ 的个数即可。

但是，在一个连通块的点中，大于当前点 $u$ 编号的点一定可以与 $u$ 有连边吗。答案是肯定有，因为令大编号的点为 $p$ ，在连通块中与 $v$ 相连，如果 $v$ 与 $u$ 直接相连，显然成立。假设 $v$ 与 $u$ 中隔了一个点 $x$，则一定有 $x < u$ 与 $x < p$ ，因为 $p$ 还没有被枚举过，如果 $x < v$，则 $u$ 、$v$ 之间便有边相连，如果 $x>v$，则 $x$ 与 $p$ 间一定能有边，于是因为 $x < u$ 与 $x < p$ 则 $u$、$p$ 之间就有边了。中间隔了 $m$ 个点也是以此类推。（**实质就是还没有被枚举过的大点一定与连通块中的每一个被枚举过的点有边相连**）

复杂度约为 $O(n \log^2 n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
const int N=1e5+5;
int n,m,fat[N];
vector<int> g[N];
int find(int pos){
	if(fat[pos]==pos) return pos;
	return fat[pos]=find(fat[pos]);
}
int root[N],cnt;
struct Segment_Tree{
	int tree[N*20],ls[N*20],rs[N*20];
	void up(int pos){
		tree[pos]=tree[ls[pos]]+tree[rs[pos]];
	}
	void update(int &pos,int l,int r,int x)
	{
		if(!pos) pos=++cnt;
		if(l==r){
			tree[pos]=1;
			return;
		}
		int mid=(l+r)>>1;
		if(x<=mid) update(ls[pos],l,mid,x);
		else update(rs[pos],mid+1,r,x);
		up(pos);
	}
	int Merge(int l,int r,int x,int y)
	{
		if(!x||!y) return x+y;
		if(l==r){
			tree[x]=tree[x]|tree[y];
			return x;
		}
		int mid=(l+r)>>1;
		ls[x]=Merge(l,mid,ls[x],ls[y]);
		rs[x]=Merge(mid+1,r,rs[x],rs[y]);
		up(x);
		return x;
	}
	int query(int pos,int l,int r,int ql,int qr)
	{
		if(ql<=l&&r<=qr) return tree[pos];
		int mid=(l+r)>>1,res=0;
		if(ql<=mid) res+=query(ls[pos],l,mid,ql,qr);
		if(qr>mid) res+=query(rs[pos],mid+1,r,ql,qr);
		return res; 
	}
}T;
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n>>m;
	for(int i=1;i<=m;i++)
	{
		int u,v;
		cin>>u>>v;
		if(u<v) swap(u,v);
		g[u].push_back(v);
		T.update(root[v],1,n,u);
	}
	ll ans=0;
	for(int i=1;i<=n;i++) fat[i]=i;
	for(int i=1;i<=n;i++)
	{
		for(auto v:g[i])
		{
			int x=find(i),y=find(v);
			if(x==y) continue;
			fat[y]=x;
			root[x]=T.Merge(1,n,root[x],root[y]);
		}
		int x=find(i);
		ans+=T.query(root[x],1,n,i+1,n);
	}
	cout<<ans;
	return 0;
}
```
