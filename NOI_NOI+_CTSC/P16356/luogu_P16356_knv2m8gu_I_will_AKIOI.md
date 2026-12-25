考虑 dp，$f_i$ 表示考虑到 $i$ 的答案。从下往上 dp 有一个 $L$ 的限制较为困难，因此从上往下 dp。这样孩子在转移的时候就只需要找他的前 $L$ 个祖先进行转移，暴力 dp 是 $O(nL)$ 的，需要优化。

假设转移是从 $j$ 转移到 $i$。数据范围启示我们考虑根号分治。大致流程是先 dfs 到一个位置，根据 $a_i$ 的大小分成两部分，对于 $a_i\le B$ 的部分用 A 方法维护转移，否则使用 B 方法维护。

### $a_i\le B$ 的部分

我们对于每一种 $a_i$ 的取值 $p$，维护所有可行的 $j$ 的 $f_j+a_j\bmod p$ 的最大值。dfs 到一个点后，求出其 $f$ 值，再枚举每一个 $p$ 加入到数据结构中便于以后的转移。我们需要维护 $O(nB)$ 次修改操作和 $O(n)$ 次查询操作。

为了平衡修改和查询的不平衡操作次数，考虑对深度序列分块，对于 $L$ 的限制，考虑给他转换为把 $j$ 放到序列下标 $dep_j$ 的位置，这样查询 $[dep_i-L,dep_i]$ 的最大值就行。对于在树上 dfs 的撤销，修改前记录每个块的最大值，撤销就给他改回去就行。这样可以做到 $O(1)$ 修改，$O(\sqrt n)$ 查询，平衡了复杂度。时间复杂度是 $O(nB+n\sqrt n)$。

::::warning[不能使用单调队列]

考虑链套菊花图，单调队列在插入一个权值的时候会把整条链上的都删除，撤销后对于新的权值还要再做一遍，会被 Hack #2 卡到 $O(n^2)$。但是其他数据没一个卡的。

::::

### $a_i>B$ 的部分

考虑 $\bmod$ 操作的意义。把序列放到值域上，下标 $a_j$ 维护 $f_j+a_j\bmod p$ 的最大值。这样就变成了查询 $[ka_i,(k+1)a_i-1]$ 的最大值，再减去 $ka_i$ 就是结果了。这里需要修改 $O(n)$ 次，查询 $O(\frac{nV}{B})$ 次。

同样考虑根号平衡，再次对值域数组分块，注意到若值域数组的块长大于 $a_i$ 的话，那么不存在同一块的查询。因此维护每一块的前缀最大值，后缀最大值，整块暴力找，散块可以 $O(1)$ 求解，这样均摊下来查询的复杂度是 $O(1)$ 的，因为每个整块最多被访问一次。修改操作直接 $O(\sqrt n)$ 维护。

注意这里有个细节，$a_i$ 可能会出现多次，这样新的权值会覆盖掉原来的。但是注意到 $f$ 具有单调性，祖先的 $f$ 肯定小于后代的 $f$。因此修改后只需要将值域数组上下标 $a_i$ 的部分变为上一次出现的 $a_j$ 的权值就行了。

由于空间问题，$a_i\le B$ 的部分需要 $O(nB)$ 的空间，因此 $B$ 只能开到 $100$，但是卡卡常也可以通过。

```cpp
#include<bits/stdc++.h>
#define N 300005
#define M 109
using namespace std;
int n,m,B=M-5,a[N],dep[N],vis[N],L[N],R[N],bel[N];
long long f[N];
vector<int>v[N],rd;
void build()
{
	for(int i=1;i<=300000;i++) bel[i]=(i-1)/B+1;
	for(int i=1;i<=bel[300000];i++) L[i]=(i-1)*B+1,R[i]=i*B;
	R[bel[300000]]=300000;
	return;
}
struct BLOCK
{
	long long a[N],pre[N],suf[N];
	void update(int x,long long y)
	{
		a[x]=y;
		pre[L[bel[x]]]=a[L[bel[x]]];
		suf[R[bel[x]]]=a[R[bel[x]]];
		for(int i=x+(x==L[bel[x]]);i<=R[bel[x]];i++) pre[i]=max(pre[i-1],a[i]);
		for(int i=x-(x==R[bel[x]]);i>=L[bel[x]];i--) suf[i]=max(suf[i+1],a[i]);
		return;
	}
	long long query(int x,int y)
	{
		long long res=max(suf[x],pre[y]);
		for(int i=bel[x]+1;i<bel[y];i++) res=max(res,pre[R[i]]);
		return res;
	}
}lxl;
struct CZXJ
{
	long long a[N],maxx[N];
	void update(int x,long long y)
	{
		maxx[bel[x]]=max(maxx[bel[x]],y);
		a[x]=y;
		return;
	}
	long long query(int x,int y)
	{
		long long res=0;
		if(bel[x]==bel[y])
		{
			for(int i=x;i<=y;i++) res=max(res,a[i]);
			return res;
		}
		for(int i=bel[x]+1;i<bel[y];i++) res=max(res,maxx[i]);
		if(maxx[bel[x]]>res) for(int i=x;i<=R[bel[x]];i++) res=max(res,a[i]);
		if(maxx[bel[y]]>res) for(int i=L[bel[y]];i<=y;i++) res=max(res,a[i]);
		return res;
	}
}ylc[M];
void dfs(int k,int fa)
{
	int last=vis[a[k]];
	long long x[M];
	rd.push_back(k);
	vis[a[k]]=k;
	dep[k]=dep[fa]+1;
	if(rd.size()>=m+2)
	{
		int x=rd[rd.size()-m-2];
		if(vis[a[x]]==x) lxl.update(a[x],0);
	}
	if(a[k]<=B)
	{
		f[k]=ylc[a[k]].query(max(1,dep[k]-m),dep[k]);
	}
	else
	{
		int i;
		f[k]=lxl.query(1,a[k]-1);
		for(i=a[k];i+a[k]-1<=300000;i+=a[k]) f[k]=max(f[k],lxl.query(i,i+a[k]-1)-i);
		f[k]=max(f[k],lxl.query(i,300000)-i);
	}
	for(int i=1;i<=B;i++) x[i]=ylc[i].maxx[bel[dep[k]]],ylc[i].update(dep[k],f[k]+a[k]%i);
	long long tmp=lxl.a[a[k]];
	lxl.update(a[k],f[k]+a[k]);
	for(int i=0;i<v[k].size();i++) if(v[k][i]!=fa) dfs(v[k][i],k);
	lxl.update(a[k],tmp);
	if(rd.size()>=m+2)
	{
		int x=rd[rd.size()-m-2];
		if(vis[a[x]]==x) lxl.update(a[x],f[x]+a[x]);
	}
	for(int i=1;i<=B;i++) ylc[i].a[dep[k]]=0,ylc[i].maxx[bel[dep[k]]]=x[i];
	rd.pop_back();
	vis[a[k]]=last;
	return;
}
signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n>>m;
	for(int i=1;i<=n;i++) cin>>a[i];
	for(int i=1;i<n;i++)
	{
		int x,y;
		cin>>x>>y;
		v[x].push_back(y);
		v[y].push_back(x);
	}
	build();
	dfs(1,0);
	cout<<*max_element(f+1,f+n+1);
	return 0;
}
```
