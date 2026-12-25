## P9731 [CEOI 2023] Balance

[题目传送门](https://www.luogu.com.cn/problem/P9731)

发现题目限制中有 $S = 2^k$，考虑分治。

发现**若把当前分治的序列分成两半，使得这两边的同种颜色的数量的差不超过 $1$，则可以满足要求**。

证明类似线段树中同一层的区间长度差不会超过 $1$。

那么重点就在于如何分颜色了。

有一种做法是：对于每一行开一个虚点，每一种颜色开一种虚点，然后跑欧拉回路给这些边定向即可，然后对于某一行，将定向为连向颜色的边，将颜色归入左边，否则归入右边。

为什么是对的呢？

​	因为若能走出欧拉回路，说明这个点的入度和出度不超过 $1$，根据上文的构造方式，恰好符合题目要求。

但是有可能会有一些点的奇数度数的，那么只需再建一个虚点，把所有奇数度数的点与这个点相连，易证这个点的度数是偶数。

注意数组一定要开大。

## code

```cpp
#include<bits/stdc++.h>
#define ll long long
#define R register
using namespace std;
const int N=5e5+5;
struct edge{int u,v;}e[N<<3];
int head[N<<3],tot;
inline void add(int u,int v){e[++tot]={v,head[u]},head[u]=tot;}
int n,s,t,col[N],id,in[N],idx[N],posl[N],posr[N],used[N<<2];
vector<int> mp[N];bool vis[N];
inline void clear(){
	for(R int i=1;i<=id;++i)head[i]=vis[i]=in[i]=0,idx[col[i]]=0,col[i]=posl[i]=posr[i]=0;
	for(R int i=1;i<=tot;++i)used[i]=0;
}
inline void dfs(int u){
	vis[u]=1;
	for(R int i=head[u];i;i=head[u]){
		int v=e[i].u;head[u]=e[i].v;
		if(used[i^1])continue;
		used[i^1]=used[i]=1;
		dfs(v);
		if(u<=n)mp[u][posr[u]--]=col[v];
		if(v<=n)mp[v][posl[v]++]=col[u];
	}
}
inline void solve(int l,int r){
	if(l>=r)return;
	id=n,tot=1;
	for(R int i=1;i<=n;++i)posl[i]=l,posr[i]=r;
	for(R int i=1;i<=n;++i){
		for(R int j=l;j<=r;++j){
			if(!idx[mp[i][j]])idx[mp[i][j]]=++id,col[id]=mp[i][j];
			add(i,idx[mp[i][j]]),add(idx[mp[i][j]],i);
			++in[i],++in[idx[mp[i][j]]];
		}
	}
	++id;
	for(R int i=1+n;i<id;++i)if(in[i]&1)add(i,id),add(id,i);
	for(R int i=1;i<=id;++i)if(!vis[i])dfs(i);
	int mid=l+r>>1;
	clear();solve(l,mid);solve(mid+1,r);
}
int main(){
	ios::sync_with_stdio(0);cin.tie(0),cout.tie(0);
	cin>>n>>s>>t;
	for(R int i=1;i<=n;++i)mp[i].resize(s+1);
	for(R int i=1;i<=n;++i){
		for(R int j=1;j<=s;++j)cin>>mp[i][j];
	}
	solve(1,s);
	for(R int i=1;i<=n;++i){
		for(R int j=1;j<=s;++j)cout<<mp[i][j]<<' ';
		cout<<'\n';
	}
	return 0;
}
```
