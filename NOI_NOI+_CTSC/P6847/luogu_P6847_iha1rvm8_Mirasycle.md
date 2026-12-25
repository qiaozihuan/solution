可以发现约束条件就是子节点被切断的时间要在祖先节点之前，否则就没机会切断了。

于是设出 dp，用 $f_{u,i}$ 表示在 $u$ 节点，它和其父亲的边在 $\le i$ 时刻被切断所得到的最大价值。


$$f_{u,i}=\begin{cases}
\max(\sum\limits_v f_{v,d_u}+val_u,\sum\limits_v f_{v,i}) & i\ge d_u
\\ \sum\limits_v f_{v,i} & i<d_u
\end{cases}$$


注意这里的 $f$ 其实是前缀最大值因为定义是 $ \le i$。暴力做的话时间复杂度 $O(nk)$。

但是这里是二维的，复杂度显然不行，一般这种二维 dp 想要优化的话，一般就是第二维通过转化为图像或者线段树合并啥的或者更难点就是找性质。本题第二维显然是整体 dp 的形式，我们只需要用 STL 或者数据结构维护第二维，每次直接继承儿子的第二维并且进行 $O(1)$ 个修改。

本题采用 ` std::map ` 来维护。

可以发现有用的点并不多，因此 map 中的第二维信息只有子树内出现的 $d_v$（相邻 $d_v$ 之间的 $f$ 是相同的）。这就会出现一个问题，在合并两个 map 的时候，假设是 $rt_u\gets rt_v$，如果 $rt_v$ 中出现过的一个值在 $rt_u$ 中没出现过，那么对应点累加的时候该点对应的值在 $rt_u$ 中将会是 $0$，这不符合前缀 $\max$ 的要求啊。于是我们考虑维护差分 $g_{u,i}$，可以注意到差分也是可以对应位置相加的且可以自动完成对于空白位置的前缀 $\max$ 要求。

这样子我们就完成了 $\sum f_{v,i}$ 的转移处理，直接启发式合并 map，然后对应位置相加即可。

现在要处理的就是单点（$d_u$ 位置） $+val_u$，并且作为前缀值往后更新前缀 $\max$。

$d_u$ 位置 $+val_u$，是很好做的，我们直接对于差分数组 $g_{u,d_u}\gets val_u$，然后不可在后面直接 $-val_u$，因为前缀 $\max$ 的要求需要保证差分数组恒正。于是我们就直接把中间的一段 $\sum g_{v,i}\le val_u$ 的差分值直接舍去即可（可以看看下面一张图），这一段是暴力往后更新，因为我们可以发现每个点只会进入 map 一次，然后最多被舍去一次，所以时间复杂度均摊是正确的。

![](https://cdn.luogu.com.cn/upload/image_hosting/sq7iptdt.png)


```cpp
#include<bits/stdc++.h>
#define pb emplace_back
#define fi first
#define se second
using namespace std;
typedef long long ll;
const int maxn=1e5+10;
map<int,ll> dp[maxn]; vector<int> G[maxn];
map<int,ll>::iterator it,it2;
int n,m,k,d[maxn],val[maxn],rt[maxn];
int merge(int u,int v){
	if(dp[rt[u]].size()<dp[rt[v]].size()) swap(rt[u],rt[v]);
	for(auto it:dp[rt[v]]) dp[rt[u]][it.fi]+=it.se;
	dp[rt[v]].clear(); return rt[u];
}
void dfs(int u){
	for(auto v:G[u]){
		dfs(v); 
		rt[u]=merge(u,v);
	}
	if(!val[u]) return ;
	dp[rt[u]][d[u]]+=val[u];
	for(it=dp[rt[u]].upper_bound(d[u]);it!=dp[rt[u]].end();it=it2){
		if(val[u]>=it->se){
			it2=it; it2++; val[u]-=it->se;
			dp[rt[u]].erase(it); 
		}else{ it->se-=val[u]; break; }
	}
}
int main(){
	cin>>n>>m>>k;
	for(int i=2;i<=n;i++){
		int fa; cin>>fa;
		G[fa].push_back(i);
	}
	for(int i=1;i<=m;i++){
		int x; cin>>x; 
		cin>>d[x]>>val[x];
	}
	for(int i=1;i<=n;i++) rt[i]=i;
	dfs(1); ll ans=0;
	for(it=dp[rt[1]].begin();it!=dp[rt[1]].end();it++) 
		ans+=it->second;	
	cout<<ans;
	return 0;
}
```
时间复杂度 $O(n\log^2 k)$。
