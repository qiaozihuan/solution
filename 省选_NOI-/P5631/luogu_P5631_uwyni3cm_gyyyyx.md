前置知识：线段树分治，并查集

和[这题](https://www.luogu.com.cn/problem/P5227)的做法完全一致。

我们称边权为 $x$ 的边为 $x$ 类边。

考虑一个数 $x$ 如何才能成为答案。

如果将 $x$ 类边全部删除后存在生成树（图联通），则答案一定不大于 $x$。

容易得出答案为这些 $x$ 中的最小值。

即我们现在要询问若干次删除若干边后图是否联通。

线段树分治加可撤销并查集即可。

具体可以看我的这篇[题解](https://www.luogu.com.cn/article/7klplxvx)。

代码：

```cpp
#include<bits/stdc++.h>
#define N 1000005
#define M 2000005
#define W 100005
using namespace std;
int n,m;
struct Edge{int u,v;};
struct Edge E[M];
vector <int> id[W];
int mx;
vector <int> Node[W<<2];
int fa[N],dep[N],cnt;
stack <int> st1,st2;
void Update(int k,int l,int r,int s,int t,int e){
	if(s<=l&&r<=t){
		Node[k].push_back(e);
		return;
	}
	int ls(k<<1),rs(k<<1|1),mid(l+r>>1);
	if(s<=mid) Update(ls,l,mid,s,t,e);
	if(t>mid) Update(rs,mid+1,r,s,t,e);
}
int Find(int x){
	if(fa[x]==x) return x;
	return Find(fa[x]);
}
inline void Merge(int x,int y){
	x=Find(x);y=Find(y);
	if(x^y){
		if(dep[x]>dep[y]) swap(x,y);
		st1.push(x);st2.push(dep[y]);
		fa[x]=y;dep[y]=max(dep[x]+1,dep[y]);
		++cnt;
	}
}
inline void Delete(){
	int x(st1.top());st1.pop();
	int d(st2.top());st2.pop();
	dep[fa[x]]=d;fa[x]=x;--cnt;
}
int Solve(int k,int l,int r){
	int tim(cnt);
	for(int i(0);i<Node[k].size();++i){
		int e(Node[k][i]);
		Merge(E[e].u,E[e].v);
	} tim=cnt-tim;
	int res(-1);
	if(l^r){
		int ls(k<<1),rs(k<<1|1),mid(l+r>>1);
		int tmp(Solve(ls,l,mid));
		if(~tmp) res=tmp;
		else res=Solve(rs,mid+1,r);
	}
	else if(cnt>=n-1) res=l;
	for(int i(1);i<=tim;++i) Delete();
	return res;
}
int main(){
	scanf("%d%d",&n,&m);
	for(int i(1);i<=m;++i){
		int w;scanf("%d%d%d",&E[i].u,&E[i].v,&w);
		id[w].push_back(i);mx=max(mx,w);
	}
	for(int i(0);i<=mx;++i)
		for(int j(0);j<id[i].size();++j){
			if(i) Update(1,0,mx,0,i-1,id[i][j]);
			if(i^mx) Update(1,0,mx,i+1,mx,id[i][j]);
		}
	for(int i(1);i<=n;++i) fa[i]=i,dep[i]=1;
	printf("%d\n",Solve(1,0,mx));
	return 0;
}
```
