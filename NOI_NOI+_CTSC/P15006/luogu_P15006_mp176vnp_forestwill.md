# 题解 P15006 \[UOI 2019 II Stage] 节日

[题目链接](https://www.luogu.com.cn/problem/P15006)

我要挑战题解区最劣解！

首先，考虑暴力动态规划。先将每个节日按 $d_i$ 从小到大排序。设 $dp_i$ 表示刚参加完第 $i$ 个节日后最多参加的节日数，$dis(i,j)$ 表示点 $i$ 到点 $j$ 的距离。转移则有 $dp_i=\max dp_j+1 (j<i,d_j+dis(c_i,c_j)\leq d_i)$。若预处理 $dis(c_i,c_j)$ 时间复杂度为 $O(m^2)$。

显然这样的时间复杂度是冲不过 $n,m\leq 2\times 10^5$ 的数据范围的。考虑优化。因为 $dp_j$ 能否转移到 $dp_i$ 与 $dis(c_i,c_j)$ 有关，考虑使用点分治优化。

对于重心树上的每个点，只考虑这个点及其子树举办的节日。此时若考虑节点为 $i$，其字树有两点 $j,k$，则有 $dis(i,j)+dis(i,k)\leq dis(j,k)$。可以发现，总有一个 $i$ 可以满足以上不等式取等，且 $dis(j,k)$ 偏大不会导致非法答案产生，所以可以直接用 $dis(i,j)+dis(i,k)$ 表示 $dis(j,k)$。

由于本人没有脑子，遂直接对树上的每个点开一颗动态开点的权值线段树。考虑点 $i$ 子树举办的节日 $j$ 时，对点 $i$ 的线段树区间查询 $[0,d_j-dis(i,c_j)]$ 的最大值然后更新 $dp_j$，接着将线段树中 $d_j+dis(i,c_j)$ 部分用 $dp_j$ 更新。

根据一开始的暴力动态规划，从 $dp_j$ 转移到 $dp_i$ 还需满足 $j<i$，所以需要将所有更新离线下来再按从小到大的顺序更新。

设值域为 $V$。根据点分树的性质，深度最多为 $\log n$，所以每个节日最多有 $\log n$ 次更新。此时时空复杂度均为 $O(m \log n \log V)$，最多过 $n,m\leq 10^5$ 的点。离散化每个点到该点子树距离可以将时空复杂度优化到 $O(m \log n \log n)$。

代码如下：

```cpp
#include<iostream>
#include<algorithm>
#include<vector>
using namespace std;
struct daan{
	int v,ct;
};
struct tree{
	int lb,ub,data;
}a[44000001];//开 long long 空间会炸 
vector<daan>v[200001],f[200001]/*f_i表示在点i举办的节日编号为f_i.v,在f_i.data时举办*/,jl[200001]/*记录更新*/;
vector<int>lsh[200001];//离散化
int n,m,c[200001],d[200001],susiz,root,siz[200001],mx[200001],dp[200001],ans,bh,pdep[200001]/*和vis数组作用一样*/,Segroot[200001]/*表示点i的线段树根节点为Segroot_i*/,px[200001];//表示举办时间第i小的节日编号为px_i
bool vis[200001];
void clp(int p)//清空节点，实际上没用 
{
	a[p].lb=a[p].ub=a[p].data=0;
}
void updata(int l,int r,int p,int x,int val)//线段树单点修改 
{
	if(l==r)
	{
		a[p].data=max(a[p].data,val);
		return;
	}
	int mid=(l+r)>>1;
	if(x<=mid)
	{
		if(a[p].lb==0)
		{
			bh++;
			clp(bh);
			a[p].lb=bh;
		}
		updata(l,mid,a[p].lb,x,val);
	}
	else
	{
		if(a[p].ub==0)
		{
			bh++;
			clp(bh);
			a[p].ub=bh;
		}
		updata(mid+1,r,a[p].ub,x,val);
	}
	a[p].data=max(a[a[p].lb].data,a[a[p].ub].data);
}
int query(int l,int r,int p,int lb,int ub)//线段树区间查询 
{
	if(ub<lb)
	  return 0;
	if(lb<=l&&r<=ub)
	  return a[p].data;
	int mid=(l+r)>>1,ret=0;
	if(lb<=mid)
	  ret=query(l,mid,a[p].lb,lb,ub);
	if(ub>mid)
	  ret=max(ret,query(mid+1,r,a[p].ub,lb,ub));
	return ret;
}
bool cmp(daan j,daan k)
{
	return d[j.v]<d[k.v];
}
bool cmp2(int j,int k)
{
	return d[j]<d[k];
}
void dfs1(int x,int fa)//求子树内重心 
{
	siz[x]=1;
	for(int z=0;z<v[x].size();z++)
	{
		if(vis[v[x][z].v]==true||v[x][z].v==fa)
		  continue;
		dfs1(v[x][z].v,x);
		siz[x]+=siz[v[x][z].v];
	}
	mx[x]=max(siz[x]-1,susiz-siz[x]);
	if(mx[x]<mx[root])
	  root=x;
}
void dfs2(int x,int fa)//求子树大小 
{
	susiz++;
	for(int z=0;z<v[x].size();z++)
	{
		if(vis[v[x][z].v]==true||v[x][z].v==fa)
		  continue;
		dfs2(v[x][z].v,x);
	}
}
void dfs4(int x,int fa,int dep,int anc)//记录anc子树举办的节日和距离anc的距离 
{
	if(dep>1e9)
	  return;
	for(int z=0;z<f[x].size();z++)
	{
		jl[f[x][z].v].emplace_back((daan){anc,dep});
		lsh[anc].emplace_back(dep+d[f[x][z].v]);//将要离散化的数据放入 
	}
	for(int z=0;z<v[x].size();z++)
	{
		if(pdep[v[x][z].v]<=pdep[anc]||v[x][z].v==fa)
		  continue;
		dfs4(v[x][z].v,x,dep+v[x][z].ct,anc);
	}
}
void calc(int x)//初始化点i的线段树根节点 
{
	bh++;
	Segroot[x]=bh;
	dfs4(x,0,0,x);
	sort(lsh[x].begin(),lsh[x].end());
	lsh[x].emplace_back(2e9);
}
void dfs3(int x)//点分治主函数 
{
	calc(x);
	vis[x]=true;
	for(int z=0;z<v[x].size();z++)
	{
		if(vis[v[x][z].v]==true)
		  continue;
		susiz=0;
		dfs2(v[x][z].v,x);
		root=0;
		dfs1(v[x][z].v,x);
		pdep[root]=pdep[x]+1; 
		dfs3(root);
	}
}
int main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	mx[0]=1e9+1;
	cin>>n;
	for(int z=1;z<n;z++)
	{
		pdep[z]=n+1;
		int j,k,l;
		cin>>j>>k>>l;
		v[j].emplace_back((daan){k,l});//使用emplace_back而不是push_back可以节省时间和空间消耗 
		v[k].emplace_back((daan){j,l});
	}
	pdep[n]=n+1;
	cin>>m;
	for(int z=1;z<=m;z++)
	{
		cin>>c[z]>>d[z];
		px[z]=z;
		dp[z]=1;
		f[c[z]].emplace_back((daan){z,d[z]});
	}
	sort(px+1,px+1+m,cmp2);//按d_i从小到大排序 
	susiz=n;
	dfs1(1,0);
	pdep[root]=0;
	dfs3(root);
	for(int z=1;z<=m;z++)
	{
		for(int y=0;y<jl[px[z]].size();y++)
		  dp[px[z]]=max(dp[px[z]],query(0,lsh[jl[px[z]][y].v].size()-1,Segroot[jl[px[z]][y].v],0,upper_bound(lsh[jl[px[z]][y].v].begin(),lsh[jl[px[z]][y].v].end(),d[px[z]]-jl[px[z]][y].ct)-lsh[jl[px[z]][y].v].begin()-1)+1);//更新dp_z的值 
		for(int y=0;y<jl[px[z]].size();y++)
		  if(d[px[z]]+jl[px[z]][y].ct<=1e9)//若相加大于值域，则在该线段树一定不能用于更新其他dp 
			updata(0,lsh[jl[px[z]][y].v].size()-1,Segroot[jl[px[z]][y].v],lower_bound(lsh[jl[px[z]][y].v].begin(),lsh[jl[px[z]][y].v].end(),d[px[z]]+jl[px[z]][y].ct)-lsh[jl[px[z]][y].v].begin(),dp[px[z]]);//用dp_z更新线段树 
		ans=max(ans,dp[px[z]]);//统计答案 
	}
	cout<<ans;
	return 0;
}
```
