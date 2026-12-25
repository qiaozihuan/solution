怎么说呢，是一个常见的套路题。

## 题意简述

给你一个无向图，还有它的边集的排列，但是不存在自环。

假如一段区间内的边构成的子图形成了环，那么认为这个区间是加强区间。

现在问你，对于每一条边，它属于多少个加强区间。

## 思路

首先注意到一个很显然的点，假如一个区间 $[l,r]$ 刚好构成了一个简单环，那么区间 $[l,r+1]$，$[l,r+2]$，$[l,m]$，$[l-1,r]$ 这些包含了 $[l,r]$ 的区间明显都是加强区间。

因此可以推导出一个简单的单调性：对于左端点 $l$，其加强区间的最小的右端点 $r$ 存在，那么当左端点右移的时候，右端点单调不减。

于是考虑双指针，维护对于每个左端点，它最小的右端点使得环成立，这里就可以用 $\mathrm{LCT}$ 维护。

现在考虑贡献，为了不重复，我们规定最短的加强区间 $[l,r]$ 的贡献不往左计算，因此它的贡献就会是两方面：当前的加强区间，以及右端点在 $[r+1,m]$ 的区间。

可以看到，对于区间 $[l,r]$ 的边，它们的贡献都是 $m-r+1$，而从 $r+1$ 开始，它们的贡献则呈现等差递减。

前者可以考虑使用差分，而后者则可以发现其差分数组整体相加，考虑转为二阶差分形式。

最后统计答案即可。

:::info[code]
```
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define FOR(i,a,b) for(int i=(int)(a);i<=(int)(b);i++)
#define V vector
#define pb push_back
const int N=4e5+10;
struct node{
	int son[2],fa;
	bool tag;
}t[N];
bool isroot(int x){
	return (t[t[x].fa].son[0]!=x)&&(t[t[x].fa].son[1]!=x);
}
void rever(int x){
	if(!x) return;
	swap(t[x].son[0],t[x].son[1]);
	t[x].tag^=1;
}
void push_down(int x){
	if(!x) return;
	if(!t[x].tag) return;
	rever(t[x].son[0]);rever(t[x].son[1]);
	t[x].tag=0;
}
void rotate(int x){
	if(!x) return;
	int y=t[x].fa,z=t[y].fa;
	int c=(t[y].son[1]==x),son=t[x].son[!c];
	if(son) t[son].fa=y;
	if(!isroot(y)) t[z].son[t[z].son[1]==y]=x;
	t[x].son[!c]=y;t[y].son[c]=son;
	t[x].fa=z;t[y].fa=x;
}
static int sta[N];
void splay(int x){
	int y=x,z=0;
	sta[++z]=y;
	while(!isroot(y)) sta[++z]=y=t[y].fa;
	while(z) push_down(sta[z--]);
	while(!isroot(x)){
		y=t[x].fa,z=t[y].fa;
		if(!isroot(y)){
			(t[y].son[0]==x)^(t[z].son[0]==y)?rotate(x):rotate(y);
		} 
		rotate(x);
	}
}
void access(int x){
	for(int y=0;x;y=x,x=t[x].fa){
		splay(x);t[x].son[1]=y;
	}
} 
void makeroot(int x){
	access(x);splay(x);rever(x);
}
int findroot(int x){
	access(x);splay(x);
	while(t[x].son[0]) push_down(x),x=t[x].son[0];
	splay(x);
	return x;
}
bool check(int u,int v){
	makeroot(u);
	if(findroot(v)!=u) return false;
	return true;
}
void link(int x,int y){
	makeroot(x);
	if(findroot(y)!=x) t[x].fa=y;
}
void cut(int x,int y){
	makeroot(x);
	if(findroot(y)!=x) return;
	if(t[y].fa!=x) return;
	if(t[y].son[0]) return;
	t[y].fa=t[x].son[1]=0;
}
int sum[N],s2[N],m;
void add(int l,int r){
	sum[l]+=(m-r+1);
	sum[r+1]-=(m-r+1);
	s2[r+1]++;
}
struct edge{
	int u,v;
}e[N];
signed main(){
	ios::sync_with_stdio(false);cin.tie(0);
	cin>>m;int l=1;
	FOR(i,1,m){
		cin>>e[i].u>>e[i].v;
		while(check(e[i].u,e[i].v)){
			add(l,i),cut(e[l].u,e[l].v),l++;
		}
		link(e[i].u,e[i].v);
	}
	FOR(i,1,m){
		sum[i]+=sum[i-1];s2[i]+=s2[i-1];
		cout<<sum[i]+(m-i+1)*s2[i]<<" ";
	}
	return 0;
}

```
:::
