## [P17891 [ICPC 2026 Nanchang I] Eating Cherries](https://www.luogu.com.cn/problem/P17891)

### 简要题意

给定一棵树，总共有 $m$ 种樱桃第 $i$ 个节点上有 $k_i$ 种樱桃。

每次可以选择一个叶节点并任意改变该节点上樱桃的种类。

定义主干枝为樱桃树的根结点到叶节点的路径。

对于 $1,2,...,n$ 号结点分别作为根节点，最少需要多少次操作，才能让每条主干枝上包含的樱桃种类均相同。

### 解题思路

看到是一棵树并且输出的答案是枚举每个节点作为根节点的，所以猜到要用换根 dp，但是还有个樱桃种类，那咋办？

欸？$m \le 6$，那不是可以状压吗！接下来考虑该怎么设计状态。

可以设计一个 $f_{u,s}$ 表示 $u$ 的子树内最终状态为 $s$ 的最小次数，但这样会很难转移，所以考虑容斥。

我们先找到以 $s$ 为最终状态该子树内最多有几个叶子满足条件，最小次数就是该子树内叶子节点个数减去这个最大值。这样连换根思路都比较清晰了。

设 $f_{u,s}$ 表示 $u$ 子树内，以 $s$ 为最终状态最多有多少叶子满足条件。

$$
f_{u,s|st_u}=f_{u,s|st_u}+f_{v,s}
$$

其中 $st_u$ 表示 $u$ 节点的樱桃种类状态。

换根中考虑 $F_{u,s}$ 表示 $u$ 的父链方向过来的叶节点。但转移注意 $f_{fa,s}$ 要减去从 $u$ 到 $fa$ 所有可能的情况，具体实现详见代码。

接下来统计答案，由于除了叶节点外都不能改，即最终 $s$ 要包含其余节点的并集。

:::success[AC]
```cpp
#include <bits/stdc++.h>
using namespace std;
const int N=2e5+5,M=64;
//N为节点数，M为状态数
int n,m,tot,mask;
int st[N],f[N][M],F[N][M],ans[N],msg[M];
bool leaf[N];//是否为叶子喵
vector<int>g[N];
inline void dfs1(int u,int fa){
	for(int v:g[u]){
		if(v==fa)continue;
		dfs1(v,u);
		for(int s=0;s<(1<<m);s++)
		f[u][s|st[u]]+=f[v][s];
	}
	if(leaf[u])f[u][st[u]]++;
	//自己先统计进去，最后再剪掉
}
inline void dfs2(int u,int fa){
	for(int v:g[u]){
		if(v==fa)continue;
		for(int s=0;s<(1<<m);s++)msg[s]=0;
		//msg用于统计所有由v转移至u的叶子
		for(int s=0;s<(1<<m);s++)
		msg[s|st[u]]+=f[v][s];
		for(int s=0;s<(1<<m);s++)
		F[v][s|st[v]]+=F[u][s]+(f[u][s]-msg[s]);
		//简单转移！
		dfs2(v,u);//由上至下
	}
	int best=0;
	for(int s=0;s<(1<<m);s++){
		if((s&mask)!=mask)continue;
		//mask是除叶子之外的状态并集
		int cnt=f[u][s]+F[u][s];
		//子树加由父链过来的叶子数
		if(leaf[u]&&s==st[u])cnt--; 
		//当前是否为叶子
		best=max(best,cnt);
	}
	ans[u]=tot-(leaf[u]?1:0)-best;
	//简单容斥！tot是总叶子树
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n>>m;
	for(int i=1,u,v;i<n;i++){
		cin>>u>>v;
		g[u].push_back(v),g[v].push_back(u);
	}
	for(int i=1;i<=n;i++)if(g[i].size()==1)leaf[i]=1;
	for(int i=1;i<=n;i++){
		int k;cin>>k;
		while(k--){int col;cin>>col;st[i]|=(1<<(col-1));}
	}
	for(int i=1;i<=n;i++){
		if(leaf[i])tot++;
		else mask|=st[i];
	}
	dfs1(1,0);dfs2(1,0);
	for(int i=1;i<=n;i++){
		cout<<ans[i]<<' ';
	}
	return 0;
}

```
:::

如果会了，能点个赞喵？
