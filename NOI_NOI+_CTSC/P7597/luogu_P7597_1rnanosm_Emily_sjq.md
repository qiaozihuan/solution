首先，考虑如果没有查询次数限制你会怎么做。

看到这个求两点间距离的询问，根节点也是知道的，不难想到可以先查询一遍 $1$ 到其它所有节点的距离，也就是每个点的深度 $dep_i$；然后询问一波所有点（除了根）的子树，子树内深度与自己差 $1$ 的点就是儿子。这样的复杂度是 $O(n^2)$ 的。

但是，如果把某个节点 $x$ 的每个儿子的子树都查询一遍，是不是有点浪费呢？对于最后一个查询到的儿子 $y$，在知道了 $x$ 的子树和 $x$ 其它儿子的子树的情况下，$y$ 的子树是可以算出来的，就可以省掉 $sz_y$ 个数的查询。

我们肯定希望最后省掉的查询越多越好，所以尽量让 $y$ 是重儿子。此时为了确定 $y$，随机化就派上了大用场：在 $x$ 的子树里随机一个 $u$（$x \neq u$），那么 $u$ 在 $y$ 的子树里（而不是 $x$ 的其它儿子）的概率是最大的。

判断 $u$ 是否在某个点的子树内也很简单：看它们之间的距离是否等于它们的深度之差就好了。

---

看到这个先查轻儿子最后重儿子的方法想到了 dsu on tree（[小声安利](https://www.luogu.com.cn/article/zbe6o3i5)）……类比一下，期望的时间复杂度就是 $O(n \log n)$ 的。

此时的查询次数主要堆在询问子树上，感性理解一下：当重儿子的大小变大的时候，正确选择重儿子的概率也随之变大；当它的大小变小的时候，虽然选对的概率变小了，但同时选错带来的多余询问也会变少。

::::success[Code]
```
#include <bits/stdc++.h>
using namespace std;
const int N=5003;
mt19937 rando(time(0));
#define int short //怕爆空间……（疑似那时的复杂度就有问题）
int n,fa[N],dep[N],sz[N],vis[N];
vector<int>g[N],v[N];//g[x] 表示 x 的儿子，v[x] 表示 x 的子树
int rnd(int l,int r){return rando()%(r-l+1)+l; }
int ask1(int x,int y){
	cout<<"? 1 "<<x<<" "<<y<<endl;
	int d;cin>>d;return d;
}
void ask2(int x){
	cout<<"? 2 "<<x<<endl;
	cin>>sz[x];
	for(int i=0,t;i<sz[x];i++){
		cin>>t;
		if(t^x) v[x].push_back(t);
	}
	v[x].push_back(x);
}
void dfs(int x){
	if(sz[x]==1) return;
	for(auto y:v[x]) if(dep[y]==dep[x]+1) fa[y]=x,g[x].push_back(y);
	int u=v[x][rnd(0,sz[x]-2)],bl=g[x].back();//u为随机到的点；bl 为重儿子
	for(int o=0;o<g[x].size()-1;o++)if(ask1(u,g[x][o])==dep[u]-dep[g[x][o]]){ bl=g[x][o];break; }
	memset(vis,0,sizeof vis);
	for(auto t:v[x]) vis[t]=1;
	for(auto o:g[x])if(o^bl){
		ask2(o); //查询轻儿子子树
		for(auto y:v[o]) vis[y]=0; //标记一下
	}
	for(auto tt:v[x]) if(vis[tt]&&tt!=x) v[bl].push_back(tt),sz[bl]++; //计算重儿子的子树
	for(auto y:g[x]) dfs(y);
}
signed main(){
	cin>>n;
	for(int i=2;i<=n;i++) dep[i]=ask1(1,i),v[1].push_back(i);
	v[1].push_back(1);sz[1]=n;
	dfs(1);cout<<"! ";
	for(int i=2;i<=n;i++) cout<<fa[i]<<" ";
	cout<<endl;
} 
```
::::
