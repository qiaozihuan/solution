从前往后考虑每一个边的权值，那么我们就要使该边的权值尽量小，这样字典序才是最优的。  

每一种边，分两种情况，在最小生成树上的边，我们称为树边，不在最小生成树上的边，称为非树边。  

我们现在先考虑非树边。  

因为非树边不在最小生成树上，因此它一定受到最小生成树的限制。我们可以先模拟一下求最小生成树的算法，从而得到约束条件。  

按边权从小到大将边排序。一条边 $(u,v)$ 未被选中，当且仅当它前面选中的边形成的若干联通块中，$u$ 和 $v$ 在同一个联通块内。转化一下可以得到一条非树边 $(u,v,w)$ 满足 $u$ 和 $v$ 在最小生成树上的简单路径上每一条边的边权都小于 $w$。  

证明也很简单，如果不满足的话，求最小生成树时就会选中该边。  

那么我们就知道当我们在考虑非树边的权值时，首先要解决 $u$ 和 $v$ 在最小生成树上的路径上的权值。我们考虑将这些路径上的边都放进同一组内。设上一个边的权值为 $idx$，$u$ 和 $v$ 对应的组中还没有确定权值的边个数为 $sum$，则当前非树边的权值为 $idx+sum+1$。设 $u$ 和 $v$ 对应的组编号为 $cnt$。我们可以开一个 $pos$ 数组记录边所在的组。当我们要给边赋权时，令其对应的 $pos$ 改为 $cnt$，再开一个 $maxx$ 设置记录每个组当前选的最大权值，按顺序填入即可。  

那么如何快速访问未被赋权的树边呢？可以考虑用并查集解决。为了方便处理，我们先把边权转化为点权，即对于一条边 $(u,v,w)$ 且 $dep_u>dep_v$，可以令 $val_u=w$，其中 $dep$ 表示深度，$val$ 表示点权值。并查集数组 $f_i$ 指向节点 $i$ 及其祖先中深度最大且未被赋权的点，每处理一个点就让 $f_i$ 指向 $i$ 的父亲节点。需要特别注意的是，当我们在处理 $u$ 到 $v$ 的权值时，$u$ 和 $v$ 的最近公共祖先不能为赋权，因为最近公共祖先代表的边权不在 $u$ 到 $v$ 中。  

接下来考虑树边就非常简单了。如果该边曾经有被分到组里，就按照 $maxx$ 求答案，求完再更新 $maxx$ 即可。如果没有，该边权值就等于 $idx+1$，同时更新对应的 $f$ 数组。
```cpp
#include<bits/stdc++.h>
using namespace std;
long long n,m,bj[300010];
long long A[300010],dep[300010],fa[300010][23];
long long f[300010],ans[300010],maxx[300010];
long long idx,cnt,pos[300010],sum;
struct edge{
	long long u,v;
}b[300010];
vector<long long>g[300010];
void DFS(long long u,long long father){
	dep[u]=dep[father]+1,fa[u][0]=father;
	for(int i=1;i<=22;i++)fa[u][i]=fa[fa[u][i-1]][i-1];
	for(int i=0;i<g[u].size();i++){
		long long v=g[u][i];
		if(v==father)continue;
		DFS(v,u);
	}
}
long long LCA(long long x,long long y){
	if(dep[x]<dep[y])swap(x,y);
	for(int i=22;i>=0;i--)
		if(dep[fa[x][i]]>=dep[y])x=fa[x][i];
	if(x==y)return x;
	for(int i=22;i>=0;i--){
		if(fa[x][i]!=fa[y][i])
			x=fa[x][i],y=fa[y][i];
	}
	return fa[x][0];
}
long long gf(long long x){
	if(f[x]==x)return f[x];
	f[x]=gf(f[x]);
	return f[x];
}
void change(long long x,long long y){
	long long L=LCA(x,y);
	x=gf(x),y=gf(y);
	while(dep[x]>dep[L]){
		if(!pos[x])pos[x]=cnt,sum++;
		if(f[x]==x)f[x]=fa[x][0];
		x=gf(f[x]);
	}
	while(dep[y]>dep[L]){
		if(!pos[y])pos[y]=cnt,sum++;
		if(f[y]==y)f[y]=fa[y][0];
		y=gf(f[y]);
	}
}
int main(){
	scanf("%lld%lld",&n,&m);
	for(int i=1;i<=m;i++)scanf("%lld%lld",&b[i].u,&b[i].v);
	for(int i=1;i<=n-1;i++){
		scanf("%lld",&A[i]);
		bj[A[i]]=1,f[i]=i;
		g[b[A[i]].u].push_back(b[A[i]].v);
		g[b[A[i]].v].push_back(b[A[i]].u);
	}
	f[n]=n;
	DFS(1,0);
	for(int i=1;i<=m;i++){
		long long u=b[i].u,v=b[i].v,ans;
		if(dep[u]>dep[v])swap(u,v);
		if(bj[i]){
			if(pos[v]){
				maxx[pos[v]]++;
				ans=maxx[pos[v]];
			}
			else {
				idx++,ans=idx;
				f[v]=fa[v][0];
			}
		}
		else {
			cnt++,sum=1;
			maxx[cnt]=idx;
			change(u,v);
			ans=idx+sum,idx+=sum;
		}
		printf("%lld ",ans);
	}
	return 0;
}
```
