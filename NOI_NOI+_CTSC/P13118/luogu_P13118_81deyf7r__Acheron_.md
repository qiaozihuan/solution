比较版的题，怎么评的紫？？完全是绿到蓝吧。

## 思路

首先明显是要缩点的。判断了 `UNBOUNDED` 后，可以直接缩点，缩成 DAG 后在上面 dp。

令 $f_u$ 为强联通分量 $u$ 最多能转成多少个，那 $f_u=\sum f_v+siz_u$，其中 $siz_u$ 表示前联通分量 $u$ 内的点的质量和。

那么现在唯一的问题就是判定一个强联通分量是否是 `UNBOUNDED`。

考虑一个点能否无限产出。如果它自己能产出两份的自己，那么它就是无限了。也就是说，对于点 $u$，如果 $R_{u,1}$ 和 $R_{u,2}$ 都能到达它本身，那么它自己就能无限产出了。

如果一个点能无限产出，那么它所产出的东西也能无限产出。也就是说，$u$ 能无限产出，那么 $R_{u,1}$ 和 $R_{u,2}$ 也能无限产出。


还有一个关键情况，如果 $R_{u,1}$ 能到达 $u$，但是 $R_{u,2}$ 不能到达 $u$，那么 $u$ 这个点就一定不会用完，因为其可以自己产出自己。那么在同时，$R_{u,2}$ 就能无限产出了。

判断点 $u$ 连出的一个点 $v$ 能否到达 $u$ 是简单的，只需要判断 $u$ 和 $v$ 是否在同一个强联通分量内即可。

判断完上述情况后，还要记得判断 $G$ 为 $0$ 的情况，这个随便判断一下都行。

## code

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=2e5+5;
const int M=4e5+5;
const int mod=1e9+7;
int t,n,u,v,cnt,top,idx,scnt,a[N],b[N],c[N],to[M],nxt[M],h[N],dfn[N],low[N],s[N],scc[N],f[N];
bool ins[N],vis[N],boom[N],boom2[N];
queue<int> q;
vector<int> g[N];
void save(int u,int v){
	to[++cnt]=v;
	nxt[cnt]=h[u];
	h[u]=cnt;
}
void bfs(){
	for(int i=1;i<=n;i++) if(c[i]){
		q.push(i);
		vis[i]=1;
	}
	while(!q.empty()){
		u=q.front();
		q.pop();
		for(int i=h[u];i;i=nxt[i]) if(!vis[to[i]]){
			q.push(to[i]);
			vis[to[i]]=1;
		}
	}
}
void tarjan(int u){
	dfn[u]=low[u]=++idx;
	s[++top]=u;
	ins[u]=1;
	for(int i=h[u];i;i=nxt[i]){
		if(!dfn[to[i]]){
			tarjan(to[i]);
			low[u]=min(low[u],low[to[i]]);
		}
		else if(ins[to[i]]) low[u]=min(low[u],dfn[to[i]]);
	}
	if(dfn[u]==low[u]){
		scnt++;
		while(s[top+1]!=u){
			scc[s[top]]=scnt;
			f[scnt]=(f[scnt]+c[s[top]])%mod;
			ins[s[top]]=0;
			top--;
		}
	}
}
void bfs2(){
	for(int i=1;i<=n;i++) if(boom[i]) q.push(i);
	while(!q.empty()){
		u=q.front();
		q.pop();
		for(int i=h[u];i;i=nxt[i]) if(!boom[to[i]]){
			q.push(to[i]);
			boom[to[i]]=1;
		}
	}
}
void clear(){
	for(int i=1;i<=n;i++) h[i]=dfn[i]=s[i]=f[i]=vis[i]=boom[i]=boom2[i]=0;
	for(int i=1;i<=scnt;i++) g[i].clear();
	idx=cnt=scnt=0;
}
int main(){
	scanf("%d",&t);
	for(int tt=1;tt<=t;tt++){
		scanf("%d",&n);
		for(int i=1;i<=n;i++){
			scanf("%d%d",&a[i],&b[i]);
			save(i,a[i]);
			save(i,b[i]);
		}
		for(int i=1;i<=n;i++) scanf("%d",&c[i]);
		bfs();
		for(int i=1;i<=n;i++) if(!dfn[i]) tarjan(i);
		for(int i=1;i<=n;i++){
			if(vis[i]&&scc[i]==scc[a[i]]&&scc[i]==scc[b[i]]) boom[i]=1;
			if(vis[i]&&scc[i]==scc[a[i]]) boom[b[i]]=1;
			if(vis[i]&&scc[i]==scc[b[i]]) boom[a[i]]=1;
		}
		bfs2();
		for(int i=1;i<=n;i++) if(boom[i]) boom2[scc[i]]=1;
		for(int i=1;i<=n;i++) for(int j=h[i];j;j=nxt[j]) if(scc[i]!=scc[to[j]]) g[scc[i]].push_back(scc[to[j]]);
		for(int i=scnt;i>=1;i--){
			if(boom2[i]) continue;
			for(auto j:g[i]) f[j]=(f[j]+f[i])%mod;
		}
		if(boom[1]) printf("Case #%d: UNBOUNDED\n",tt);
		else printf("Case #%d: %d\n",tt,f[scc[1]]);
		clear();
	}
	return 0;
}
```

容易发现是联考代码改的。
