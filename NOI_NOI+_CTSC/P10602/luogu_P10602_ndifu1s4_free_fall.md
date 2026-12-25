给定一棵树，树上每个节点（除了 $1$ 号节点）都有一个邮递员，邮递员想将信送到 $1$ 号节点，他要花 $w_i$ 时间准备，每走一个单位长度花费 $v_i$ 时间，他还可以将信交给遇到的邮递员代他送信。求每个节点上的邮递员将信送到 $1$ 号节点所花的最短时间。

树上问题通常转化为序列问题更加方便思考，如果是一条链，我们应该如何解决问题？

设 $i$ 号节点上的邮递员将信送到所花的时间为 $f_i$，$i$ 号节点距离 $1$ 号节点的距离为 $dis_i$。

我们假设当前节点为 $i$，$i$ 节点之前的任意节点 $j$ 的答案已经被计算出，那么我们容易得到以下转移方程：

$f_i=w_i+\min_{\forall j} f_j+(dis_i-dis_j)v_i$

暴力枚举所有 $j$，时间复杂度 $O(n^2)$。

但其实看到这个式子之后，优化已经很显然了，我们把 $j$ 当作最优的那个点，去掉 $\min$，这样式子更好看一点：

$f_i=w_i+f_j+(dis_i-dis_j)v_i$

$f_i=w_i+f_j+dis_i\times v_i-dis_j\times v_i$

$f_i-dis_i\times v_i-w_i=-dis_j\times v_i+f_j$

转化成这个样子之后我们可以将这个问题变成：有许多形式为 $y=k\times x+b$ 的直线，它们的 $k=-dis_j$，$b=f_j$，求一条直线 $x=v_i$ 与这些直线相交的点的纵坐标的最小值 $mi$，那么 $f_i$ 就等于 $mi+dis_i\times v_i+w_i$。

于是我们可以使用李超线段树来维护这些线段，时间复杂度为 $O(n\log n)$。

回到树上，一个邮递员有可能遇到的邮递员只有可能是当前节点到 $1$ 号节点的路径上的，所以对于每一个树上的节点来说，相当于在 $1$ 号节点到它的路径上做序列上一样的操作。

那么问题就变得清晰起来了，我们需要维护 $1$ 号节点到 $i$ 这条路径上的所有线段，于是我们可以利用可持久化李超树，每次加入一条线段就在它父亲节点的李超树基础上增加，查询也是在它的父亲上查询，这样其它无关节点中的线段就不会影响到我们的查询结果。因为李超树使用的也是永久化标记，所以可持久化起来非常方便，时间复杂度还是 $O(n\log n)$。直接描述可能有点抽象，具体内容见代码：

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
inline int read(){
	int x=0,f=1;
	char ch=getchar();
	for(;!isdigit(ch);ch=getchar())if(ch=='-')f=-f;
	for(;isdigit(ch);ch=getchar())x=(x<<1)+(x<<3)+(ch^48);
	return x*f;
}
const int N=1e5+5,M=N*40,inf=0x3f3f3f3f3f3f3f3f;
int n,tot,w[N],v[N],dis[N],f[N];
int a[N],uni;
struct kk{int to,val;};
vector<kk> edge[N];
struct line{
	int k,b;
	int f(int x){return k*x+b;}
}line[N];
int rt[N];
struct LC_tree{
	int t[M],ls[M],rs[M],tot;
	int change(int p,int l,int r,int id){
		int now=++tot,mid=l+r>>1;
		t[now]=t[p],ls[now]=ls[p],rs[now]=rs[p];
		if(line[t[now]].f(a[mid])>line[id].f(a[mid]))swap(t[now],id);
		if(l==r)return now;
		if(line[t[now]].f(a[l])>line[id].f(a[l]))ls[now]=change(ls[p],l,mid,id);
		if(line[t[now]].f(a[r])>line[id].f(a[r]))rs[now]=change(rs[p],mid+1,r,id);
		return now;
	}
	int query(int p,int l,int r,int x){
		if(l==r)return line[t[p]].f(a[x]);
		int mid=l+r>>1,res=line[t[p]].f(a[x]);
		if(x<=mid)res=min(res,query(ls[p],l,mid,x));
		if(mid<x)res=min(res,query(rs[p],mid+1,r,x));
		return res;
	}
}lc;
void dfs(int now,int las){
	if(now!=1)f[now]=lc.query(rt[las],1,uni,v[now])+dis[now]*a[v[now]]+w[now];
	line[++tot]={-dis[now],f[now]};
	rt[now]=lc.change(rt[las],1,uni,tot);//在父亲的基础上增加线段
	for(int i=0;i<edge[now].size();i++){
		int to=edge[now][i].to,val=edge[now][i].val;
		if(to==las)continue;
		dis[to]=dis[now]+val;
		dfs(to,now);
	}
	return;
}
signed main(){
	n=read();
	for(int i=1;i<n;i++){
		int u=read(),v=read(),w=read();
		edge[u].push_back({v,w});
		edge[v].push_back({u,w});
	}
	for(int i=2;i<=n;i++){
		w[i]=read(),v[i]=read();
		a[++uni]=v[i];
	}
	sort(a+1,a+uni+1);
	uni=unique(a+1,a+uni+1)-a-1;
	for(int i=1;i<=n;i++)v[i]=lower_bound(a+1,a+uni+1,v[i])-a;
	line[0]={0,inf};
	dfs(1,0);
	for(int i=2;i<=n;i++)printf("%lld ",f[i]);
	printf("\n");
	return 0;
}
```
