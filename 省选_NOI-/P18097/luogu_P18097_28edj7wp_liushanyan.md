# P18097 [CCPC 2026 长春站] 异或王国

## 思路

我们令 $C_i=A_i\oplus B_i$，即表示第 $i$ 位是否需要更改，并补充定义 $C_0=0$。我们令 $D_i=C_i\oplus C_{i-1}$，通过差分处理区间操作。于是翻转区间 $\left[l,r\right]$ 便等价于翻转 $D_l$ 和 $D_{r+1}$。考虑对于每个 $\left[l_i,r_i+1\right]$ 建一条从 $l_i$ 到 $r_i+1$ 的双向边。

于是对于每个连出的连通块 $S$，可通过一系列操作使得 $\forall i\in S,D_i=0$ 的充分必要条件为初始时 $\displaystyle\sum_{i\in S}\left[D_i=1\right]\equiv0\pmod{2}$。

必要性是显然的，充分性可从 $S$ 中选出一颗生成树，通过将所有 $D_i=1$ 的点移动至根来证明。

当我们删除一条边时，如果它的两个顶点依旧连通，则答案一定不变。否则查看该边所连起的两个连通块是否都满足 $\displaystyle\sum_{i\in S}\left[D_i=1\right]\equiv0\pmod{2}$ 来更新答案。

实现时，“删除一条边时，它的两个顶点是否依旧连通？”可用 Tarjan 求出双连通分量判断。接下来，将双连通分量缩点，形成一片森林，通过预处理每子树 $T$ 的 $\left(\displaystyle\sum_{i\in T}\left[D_i=1\right]\right)\bmod{2}$ 可快速判断 $\displaystyle\sum_{i\in S}\left[D_i=1\right]\equiv0\pmod{2}$ 是否成立。

还有一个特殊情况：凡是含有点 $n+1$ 的连通块一定存在一种操作方式使 $\displaystyle\sum_{i\in S}\left[D_i=1\right]\equiv0\pmod{2}$，此时要特判一下。

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
int t1,n,m,l[200005],r[200005],head[200005],nxt[400005],to[400005],cnt,dfn[200005],low[200005],s[200005],t,sc,scc[200005],sz[200005],f[200005],father,d[200005];
bool b[200005],vis[200005],a[200005],ans;
string S,T;
void add(int u,int v){
	nxt[++cnt]=head[u];
	to[cnt]=v;
	head[u]=cnt;
}
void tarjan(int u,int in){
	dfn[u]=low[u]=++cnt;
	s[++t]=u;
	vis[u]=1;
	for(int i=head[u];i;i=nxt[i]){
		if((i+1^in+1)==1){
			continue;
		}
		int v=to[i];
		if(!dfn[v]){
			tarjan(v,i);
			low[u]=min(low[u],low[v]);
		}
		else if(vis[v]){
			low[u]=min(low[u],dfn[v]);
		}
	}
	if(dfn[u]==low[u]){
		sc++;
		while(t){
			int x=s[t--];
			vis[x]=0;
			scc[x]=sc;
			sz[sc]++;
			if(u==x){
				break;
			}
		}
	}
}
void dfs(int u,int fa){
	f[u]=father;
	for(int i=head[u];i;i=nxt[i]){
		int v=to[i];
		if(v==fa){
			continue;
		}
		d[v]=d[u]+1;
		dfs(v,u);
		a[u]^=a[v];
	}
}
int maxid(int u,int v){
	return d[u]>d[v]?u:v;
}
int main(){
	scanf("%d",&t1);
	while(t1--){
		cin>>n>>m>>S>>T;
		S='0'+S;
		T='0'+T;
		for(int i=1;i<=n;i++){
			b[i]=(S[i]-'0')^(T[i]-'0')^(S[i-1]-'0')^(T[i-1]-'0');
		}
		memset(head,0,4*n+8);
		cnt=0;
		for(int i=1;i<=m;i++){
			scanf("%d%d",&l[i],&r[i]);
			add(l[i],r[i]+1);
			add(r[i]+1,l[i]);
		}
		memset(dfn,0,4*n+8);
		memset(low,0,4*n+8);
		memset(vis,0,n+2);
		memset(sz,0,4*n+8);
		memset(scc,0,4*n+8);
		cnt=sc=t=0;
		for(int i=1;i<=n+1;i++){
			if(!dfn[i]){
				tarjan(i,0);
			}
		}
		memset(head,0,4*sc+4);
		cnt=0;
		for(int i=1;i<=m;i++){
			if(scc[l[i]]!=scc[r[i]+1]){
				add(scc[l[i]],scc[r[i]+1]);
				add(scc[r[i]+1],scc[l[i]]);
			}
		}
		memset(a,0,sc+1);
		for(int i=1;i<=n;i++){
			a[scc[i]]^=b[i];
		}
		memset(d,0,4*sc+4);
		memset(f,0,4*sc+4);
		father=scc[n+1];
		dfs(scc[n+1],0);
		for(int i=1;i<=sc;i++){
			if(!f[i]){
				father=i;
				dfs(i,0);
			}
		}
		ans=1;
		for(int i=1;i<=sc;i++){
			if(f[i]==i&&i!=scc[n+1]&&a[i]){
				ans=0;
			}
		}
		for(int i=1;i<=m;i++){
			if(scc[l[i]]!=scc[r[i]+1]&&(a[maxid(scc[l[i]],scc[r[i]+1])]||f[maxid(scc[l[i]],scc[r[i]+1])]!=scc[n+1]&&a[f[maxid(scc[l[i]],scc[r[i]+1])]])){
				printf("0");
			}
			else{
				printf("%d",ans);
			}
		}
		printf("\n");
	}
	return 0;
}
```
