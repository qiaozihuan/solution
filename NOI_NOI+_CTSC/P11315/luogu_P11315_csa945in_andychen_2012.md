观察数据范围，我们发现如果要取得满分，就必须要使 $l \le 20$。

而考虑到 $n \le 1000$，我们发现 $l=2 \log n$ 是恰好的。

自然地，我们可以想到将点的编号压缩成二进制存到 01 串中，那么一个点上恰好可以存两个点的编号。

一般来说我们遍历一棵树会使用 dfs，因此我们可以自然地想到节点上要存储其 dfn 序 $+1$ 对应的点。当然，我们必然要存每个节点的父亲。

在速通时，我们会先将起始点移动到根节点（这里我设为 1）。然后按照 dfn 序遍历，如果其 dfn 序 $+1$ 对应的点不为其儿子，则为其某个祖宗的下一个要遍历的点，因此在 dfs 的时候返回下一个要遍历的点即可。

具体可看代码，实现较简单。


```cpp
#include "speedrun.h"
#include<cstdio>

const int N=1005;
struct node{
	int to,nxt;
}e[N<<1];
int head[N],cnt;
inline void add(int u,int v){
	e[++cnt]={v,head[u]};
	head[u]=cnt;
}
int dfn[N],tot;
int to[N],f[N];
inline void dfs(int u,int fa){
	dfn[u]=++tot;to[tot]=u;
	f[u]=fa;
	for(int i=head[u];i;i=e[i].nxt){
		int v=e[i].to;
		if(v==fa) continue;
		dfs(v,u);
	}
}

void assignHints(int subtask, int N, int A[], int B[]) {
	setHintLen(20);
	for(int i=1;i<N;++i){
		add(A[i],B[i]);
		add(B[i],A[i]);
	}
	dfs(1,0);
	for(int i=1;i<=N;++i){
		for(int j=1;j<=10;++j){
			if((f[i]>>(j-1))&1) setHint(i,j,1);
		}
		for(int j=11;j<=20;++j){
			if((to[dfn[i]+1]>>(j-11))&1) setHint(i,j,1);
		}
	}
}

bool vis[N];

int dfs2(int u){
	vis[u]=1;
	int v=0,fa=0;
	for(int i=11;i<=20;++i) if(getHint(i)) v|=1<<(i-11);
	for(int i=1;i<=10;++i) if(getHint(i)) fa|=1<<(i-1);
	if(!v) return 0;
	if(!vis[v]){
		if(!goTo(v)){
			if(fa) goTo(fa);
			return v;
		}
		int nxt=dfs2(v);
		while(nxt){
			if(!goTo(nxt)){
				if(fa) goTo(fa);
				return nxt;
			}
			nxt=dfs2(nxt);
		}
	}
	else{
		if(fa) goTo(fa);
		return 0;
	}
	return 0;
}

void speedrun(int subtask, int N, int start) {
	while(start!=1){
		int fa=0;
		for(int i=1;i<=10;++i) if(getHint(i)) fa|=1<<(i-1);
		goTo(fa);
		start=fa;
	}
	dfs2(start);
}
```
