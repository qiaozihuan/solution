简要题意：给出一张竞赛图，求以每个点为起点的最长简单路径。

关于竞赛图有一些经典性质：

1. 存在哈密顿回路 $\lrArr$ 图强连通（Camion 定理）。

2. 缩点后必存在一种将所有 SCC 编号为 $1\sim k$ 的方案，使得对于每对 $i<j$ 都有 $i\to j$ 的边，且不存在其它边。

对于点 $x$，答案显然有上界为 $x$ 能到达的点数，并且这个是可以取到的：

>先在 $x$ 所在的 SCC 以哈密顿回路（由性质 $1$ 知必然存在）遍历每个点，再到下一个 SCC 重复如此，直到最后一个。
>
>由性质 $2$ 可知这是取到上界的。

根据上述方式不难构造答案，考虑如何对强连通竞赛图求出哈密顿回路。

先找出一条哈密顿路径 $a$，这个可以直接 DFS 求出。

增量构造，假设已经构造出 $a_{1\sim k-1}$ 的哈密顿回路，考虑插入 $a_k$。

由强连通性可知一定前面的哈密顿回路上一定存在边 $u\to v$ 满足存在 $u\to a_k,a_k\to v$，可以将 $a_k$ 插到 $u,v$ 中间。

暴力模拟即可，时间复杂度 $\mathcal O(n^2)$。

```cpp
#include<bits/stdc++.h>
using namespace std;int n,m,a[2005];vector<int>ans,tmp,s[2005];bitset<2005>vis,G[2005];
void dfs(int x){a[x]=m,vis[x]=0;for(int p;(p=(vis&G[x])._Find_first())<=n&&(dfs(p),1););s[m].push_back(x);}
void work(int x,auto &res){auto p=s[a[x]];auto l=p.begin(),r=p.end();res={},rotate(l,find(l,r,x),r);for(int p:p) res.push_back(p);}
int main(){
	for(int i=scanf("%d",&n)^3,c;i<=n;i++)
		for(int j=1;j<i;(c&1?G[j++][i]:G[i][j++])=1)
			while((c=getchar())&~1^48);vis.set().flip(0);
	for(int i=1;i<=n;G[i++].flip()) if(vis[i]) dfs(i);
	for(int i:s[vis.set()[0]=0]|views::reverse) if(vis[i]){
		m++,dfs(i);auto &p=s[m];for(int j=1,h=1;j<p.size();j++) for(int k=0;k<h;k++)
			if(G[p[k]][p[j]]){rotate(p.begin(),p.begin()+k,p.begin()+h),h=j+1;break;}
	}for(int i=1;i<=n;i++){work(i,ans);
		for(int j=a[i]+1;j<=m;work(s[j++][0],tmp),ans.append_range(tmp));
		printf("%d",ans.size());for(int p:ans) printf(" %d",p);puts("");}
	return 0;
}
```
