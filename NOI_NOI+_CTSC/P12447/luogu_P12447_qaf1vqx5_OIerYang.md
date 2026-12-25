需要大脑健全的交互题~

提供一个 $2.5n\log n$ 的简单做法，$2n\log n$ 在[这里](https://www.luogu.com.cn/article/aq2xswen)。

考虑点分治的思想，在每次插入一个点时不断找到重心缩小它所在的子树，理论上操作是 $1.5n\log n$ 的，然后为了保证一个点在插入时连接的父亲节点已经插入，就 sort 一遍，需要操作数是 $n\log n$ 的，总共是 $2.5n\log n$，严格能过。

考虑在找中心的地方是怎么做的：

找到当前的重心 $C$（统计剩下的子树的 sz 来快速得到），然后考虑这个重心的子节点：

- 如果没有子节点，那 $u$ 就是子节点，直接连边。

- 如果有 1 个子节点，考虑询问 $u,C,c_0$，如果离 $c_0$ 近，就是在 $c_0$ 的子树中，否则和 $C$ 相连。

- 如果有 2 个，询问 $u,c_0,c_1$，如果一样近，说明 $u$ 是 $C$ 的子节点，否则离谁近就在谁的子树中。

- 如果有 3 个，则询问 $u,c_0,c_1$，把一样近的情况归入 $c_2$ 即可，因为 $C$ 没有更多的子树了。

这样操作数在非适应下严格小于 $2.5n\log n$。

:::success[Code]
```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int N=1010;
int ask(int a,int b,int c){
	cout<<"?"<<' '<<a<<' '<<b<<' '<<c<<endl;
	int x; cin>>x;
	return x;
}
int n,p[N];
vector<int>g[N];
int sz[N];
bool vis[N];
void add(int u,int v){
	g[u].push_back(v),g[v].push_back(u);
}
int get_sz(int u,int fa){
	sz[u]=1;
	for(auto v:g[u])if(!vis[v] && v!=fa) sz[u]+=get_sz(v,u);
	return sz[u]; 
}
int get_cent(int u,int fa,int tot){
	for(auto v:g[u])if(!vis[v] && v!=fa){
		if(sz[v]>tot/2) return get_cent(v,u,tot);
	}
	return u;
}
void insert(int u){
	int cur=1,from=0;
	for(int i=1;i<=n;i++) vis[i]=0;
	while(1){
		int tot=get_sz(cur,0),C=get_cent(cur,0,tot);
		vector<int>c;
		for(int v:g[C])if(!vis[v]) c.push_back(v);
		int k=c.size();
		if(k==0) {add(C,u); break;}
		if(k==1){
			if(ask(u,C,c[0])==1) {add(C,u); break;}
			else cur=c[0],from=C;
		}
		if(k==2){
			int res=ask(u,c[0],c[1]);
			if(res==0) {add(C,u); break;}
			if(res==1) cur=c[0],from=C;
			else cur=c[1],from=C;
		}
		if(k==3){
			int res=ask(u,c[0],c[1]);
			if(res==0) cur=c[2],from=C;
			if(res==1) cur=c[0],from=C;
			if(res==2) cur=c[1],from=C;
		}
		vis[from]=1;
	}
}

int memo[N][N];
bool cmp(int a,int b){
	if(a==b) return 0;
	if(~memo[a][b]) return memo[a][b]==1;
	int res=ask(1,a,b);
	memo[a][b]=res;
	if(res==0) memo[b][a]=0;
	else memo[b][a]=3-res;
	return res==1;
}
int main(){
	memset(memo,-1,sizeof memo); 	
	scanf("%d",&n);
	for(int i=1;i<=n;i++) p[i]=i;
	stable_sort(p+2,p+1+n,cmp);
	for(int i=2;i<=n;i++) insert(p[i]); 
	cout<<"!"<<endl;
	for(int u=1;u<=n;u++){
		for(auto v:g[u])if(u<v) printf("%d %d\n",u,v);
	}
	return 0;
}
```
:::
