好题。我也就会做图论和构造了。

## 题意简述

给定大小为 $n$ 的无向图，构造一个大小不超过 $5n$ 的过点 $s$ 的回路，使得经过它后每个点访问次数的奇偶性满足要求。

## 题目分析

**把题中的 $a_i$ 叫作 $c_i$**，因为~~这更自然~~ $a$ 我要用。称 $c_i$ 为奇数的点为**奇点**，$c_i$ 为偶数的点为**偶点**。

先不考虑大小限制，尝试找到一个充要条件。

::::success[观察一]{open}
**若存在一个 $s$ 无法到达的奇点，则回路不存在。**

显然。
::::

::::success[观察二]{open}
**若奇点有偶数个且均在 $s$ 所在连通块内，则回路存在。**

考虑对于每个除 $s$ 以外的奇点 $x$，找到一条从 $s$ 到 $x$ 的简单路径，沿着这条路径走到 $x$，再走回 $s$，则同时改变了 $c_s$ 和 $c_x$ 的奇偶性。由于奇点有偶数个，因此最终所有奇点都可以被消除。
::::

::::success[观察三]{open}
**若奇点有奇数个且均在 $s$ 所在连通块内，且图中存在一个可以从 $s$ 到达的奇环，则回路存在。**

设 $x$ 为奇环上的一点，我们找到一条从 $s$ 到 $x$ 的简单路径，沿着这条路径走到 $x$，再绕着奇环走一圈，再走回来，发现奇环上除 $x$ 以外的点的 $c$ 均被改变，$c_s$ 的奇偶性也被改变，于是 $s$ 所在连通块剩下偶数个奇点，由观察二知回路存在。
::::

::::success[观察四]{open}
**若奇点有奇数个且均在 $s$ 所在连通块内，但图中不存在一个可以从 $s$ 到达的奇环，则回路不存在。**

也就是说，$s$ 所在连通块是一个二分图，那么连通块中的回路必有偶数个结点。考虑 $C=\sum\limits_{i=1}^{n} c_i$，走过一个回路，$C$ 的奇偶性不会改变，因而无法找到满足条件的回路。
::::

结合观察一到观察四，我们得到了回路存在的充要条件，接下来考虑大小限制。**以下假设原图连通且回路存在**。

限制很松，我们考虑加强一下限制以简化实现，**要求每个点都至少经过一次**，于是可以考虑取原图的一棵**生成树**，以 $s$ 为根做**欧拉环游**。

若奇点有奇数个，我们先找到一个奇环，将上面的点的奇偶性翻转，那么问题转化为奇点有偶数个的情况。这一步可以考虑对生成树做**黑白染色**，然后找到一个**连接两同色点的非树边** $(a,b)$，则它们树上简单路径和该非树边构成一个奇环。最后不要忘了在经过奇环时把奇环拼上去，

奇点有偶数个时，我们考虑 dfs 的过程：遍历到点 $x$ 时，我们先走到 $x$，再依次遍历它的儿子的子树，再走出 $x$ 走到 $fa_x$。那么此时若 $c_x$ 为奇数，我们从 $x$ 走出后再走回 $x$，再走出 $x$，则 $c_x$ 和 $c_{fa_x}$ 的奇偶性被同时改变，称此操作为一个**折回**。这并不会改变奇点个数的奇偶性，因此当我们最终走回 $s$ 时，$c_s$ 必为偶数。

分析一下我们构造的这个回路的大小：欧拉环游大小不超过 $2n$，奇环大小不超过 $n$，折回总大小不超过 $2n$，总共不超过 $5n$。实际上可以做到更优。

细节较多。可以做到线性。

## 代码

```cpp
#include<bits/stdc++.h>
#define N 200005
using namespace std;
int t,n,m,s,p,l,i,j,a[N],b[N],c[N],f[N],g[N],d[N],r[N];
vector<int>e,u,u2,v[N];
int find(int x){
	if(x==f[x])return x;
	return f[x]=find(f[x]);
}
void color(int x,int y){
	g[x]=y;
	d[x]=d[y]+1;
	for(auto i:v[x])if(i!=y)color(i,x);
}
int lca(int x,int y){
	if(d[x]<d[y])swap(x,y);
	while(d[x]>d[y])x=g[x];
	while(x!=y){
		x=g[x];
		y=g[y];
	}
	return x;
}
void dfs(int x,int y){
	if(x!=s){
		e.push_back(x);
		c[x]++;
	}
	for(auto i:v[x]){
		if(i==y)continue;
		dfs(i,x);
		e.push_back(x);
		c[x]++;
	}
	if(c[x]&1){
		e.push_back(y);
		c[y]++;
		e.push_back(x);
		c[x]++;
	}
}
int main(){
	cin.tie(0)->sync_with_stdio(0);
	cin>>t;
	while(t--){
		cin>>n>>m>>s;
		for(i=1;i<=n;i++){
			f[i]=i;
			v[i].clear();
			cin>>c[i];
		}
		for(i=0;i<m;i++){
			cin>>a[i]>>b[i];
			if(find(a[i])!=find(b[i])){
				f[find(a[i])]=find(b[i]);
				v[a[i]].push_back(b[i]);
				v[b[i]].push_back(a[i]);
			}
		}
		p=0;
		for(i=1;i<=n;i++){
			if(c[i]&1){
				if(find(s)!=find(i))goto g;
				p++;
			}
		}
		u.clear();
		u2.clear();
		if(p&1){
			color(s,0);
			for(i=0;i<m;i++){
				if(find(a[i])==find(s)&&(d[a[i]]&1)==(d[b[i]]&1)){
					l=lca(a[i],b[i]);
					for(j=a[i];j!=l;j=g[j])u.push_back(g[j]);
					for(j=b[i];j!=l;j=g[j])u2.push_back(g[j]);
					if(u2.size()){
						u2.pop_back();
						reverse(u2.begin(),u2.end());
						for(auto j:u2)u.push_back(j);
						u.push_back(b[i]);
					}
					u.push_back(a[i]);
					for(auto j:u)c[j]++;
					goto h;
				}
			}
			goto g;
		}
		h:e.clear();
		dfs(s,0);
		cout<<"Yes\n"<<e.size()+u.size()<<'\n';
		if(u.size()&&s==u.back()){
			for(auto i:u)cout<<i<<' ';
			u.clear();
		}
		for(auto i:e){
			cout<<i<<' ';
			if(u.size()&&i==u.back()){
				for(auto j:u)cout<<j<<' ';
				u.clear();
			}
		}
		cout<<'\n';
		continue;
		g:cout<<"No\n";
	}
}
```
