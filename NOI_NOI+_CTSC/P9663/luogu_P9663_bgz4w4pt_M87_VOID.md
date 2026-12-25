**前情不提要：**[可能不会更好但一定不会更差的阅读体验。](https://www.luogu.com.cn/article/bgz4w4pt)

这题神了。

本题解将尽量使用简单易懂的语言带大家理解这道神秘组合计数。参考了[这篇文章](https://www.luogu.com.cn/article/6ymd203k)的思路。

## 题意简述

[题目链接。](https://www.luogu.com.cn/problem/P9663)给定一颗 $n$ 个节点且以 $r$ 为根的树，问对于所有可能的拓扑序列中：

$$
\sum ^ { i = 1 } _ { n - 1 } | p _ i - p _ { i + 1 } |
$$

的和，对 $10 ^ 9 + 7$ 取模。

## 题目分析

显然这题这么难的组合数只能用 DP。

看到拓扑序比较难分析，考虑先计算每个根为 $u$ 的子树内部，其**儿子节点位置一定在 $u$ 后**的合法序列方案数。我们将其定义为 $f _ u$。

很显然这个 $f _ u$ 可以通过其儿子的 $f$ 乘积（方案数相乘）和 $u$ 每个子树的节点在排列中位置的方案数相乘求得，具体地，设前 $v$ 个儿子子树的大小之和为 $sum _ v$，当前子树大小之和为 $siz _ v$，则：

$$
f _ u = \prod _ v f _ v \times \binom { sum _ v }{ siz _ v }
$$

这部分用一个 dfs 实现，但是考虑了每个子树内部还是不好讨论，我们拓展一下：设 $g _ u$ 表示以节点 $u$ 为根时，**整棵树**的合法排列总数‌，包含其兄弟和父节点，显然这玩意可以从对应的 $f$ 转移过来。

对于 $u$ 的每一个儿子 $v$，我们先继承父节点的结果，原因显然。然后我们枚举 $u$ 另一个与其不同的儿子 $tv$，转移兄弟节点，兄弟节点显然怎么排列都和上面 $f$ 的转移一样。然后再计算上 $v$ 这个子树的贡献就好了（注意我们求的是 $v$，所以算 $v$ 子树时记得减去 $v$ 本身这个节点）。

$$
g _ v = \binom { siz _ u - 2 } { siz _ v - 1 } \times \prod _ { tv \not = v } f _ { tv } \times \binom { sum _ { tv } } { siz _ { tv } }
$$

其中 $siz _ u - 2$ 即为 $u$ 子树中除了 $u$ 和 $v$ 的节点数，实际实现中可以直接求，这部分再用一个 dfs。

之后我们就可以 DP 了。由于原题中是相邻产生贡献，那我们也枚举相邻——我们设 $dp _ { u , j , k }$ 代表仅考虑子树 $u$，节点 $k$ （相当于该位值为 $k$，记住这个待会要考）位于其拓扑序第 $j$ 位的方案数。那么显然对于一对的 $u$ 和 $v$ 拓扑序位于 $i$ 和 $j$，产生贡献当且仅当两点对应子树合并序列后相邻，则方案数可推得为：

$$
\binom { i + j - 2 } { i - 1 } \times \binom { siz _ a + siz _ b - i - j } { siz _ a - i }
$$

我们现在枚举 $u$ 的每个 $v$ 得出相应的 $dp$，要注意的是从 $v$ 节点继承答案的时候依旧要乘上 $u$ 除了 $v$ 的其他儿子任意排列的方案数，这点贯穿全文。初始对于每一个 $u$ 显然 $dp _ { u  ,1 , u } = f _ u$。这样我们就可以先行计算出方案数了。

但是你注意到这个枚举计算贡献的过程是 $O ( n ^ 4 )$ 的，拉完了，怎么办呢。不要急我们转换思路，发现枚举每一个 $u$ 存在的贡献都是 $v$ 的一个前缀，那就好办了。我们对 $dp$ 取一个前缀和数组 $sum$，那么我们除了两个子树中 $i$ 和 $j$ 就只需要枚举位值 $k$ 就好了。直接用前缀和统计，乘上两个位置的 $dp$ 继承最后乘上 $k$ 就好了。

这个地方有一些实现细节：我们拆分绝对值，分成 $i$ 所在子树位值较大和 $j$ 所在子树位值较大分别讨论，最后**记得乘上其余兄弟节点的方案数**就可以了。并且显然我们还需要解决 $i$ 和 $j$ 在同一子树下相邻的情况，这个我们直接处理就好了，没必要前缀和。你可能还会说啊我父节点和兄弟节点那么多情况我一个个讨论不直接爆炸了吗，那我问你，我们刚刚都处理出 $g$ 了为什么不用呢对吧。

实现具体细节见代码，对的，上面那一大坨都放在 `dfs3` 内。

## AC code

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N=204;
const int MOD=1e9+7;
ll n,r,f[N],g[N],siz[N],c[N][N];
ll ans,dp[N][N][N],sum[N][N][N];
ll tot,head[N];
struct Edge{
	ll to,nxt;
}e[N<<1];
void add_edge(ll u,ll v){
	e[++tot].to=v;
	e[tot].nxt=head[u];
	head[u]=tot;
}
void init(){
	for(int i=0;i<=n;i++){
		c[i][0]=c[i][i]=1;
		for(int j=1;j<i;j++){
			c[i][j]=(c[i-1][j]+c[i-1][j-1])%MOD;
		}
	}
}
void dfs1(ll u,ll fa){
	siz[u]=1;
	f[u]=1;
	for(int i=head[u];i;i=e[i].nxt){
		ll v=e[i].to;
		if(v==fa){
			continue;
		}
		dfs1(v,u);
		siz[u]+=siz[v];
		f[u]=f[u]*f[v]%MOD*c[siz[u]-1][siz[v]]%MOD;
	}
}
void dfs2(ll u,ll fa){
	for(int i=head[u];i;i=e[i].nxt){
		ll v=e[i].to;
		if(v==fa){
			continue;
		}
		g[v]=g[u];
		ll now=0;
		for(int j=head[u];j;j=e[j].nxt){
			ll tv=e[j].to;
			if(tv==fa||tv==v){
				continue;
			}
			now+=siz[tv];
			g[v]=g[v]*f[tv]%MOD*c[now][siz[tv]]%MOD;
		}
		now+=siz[v]-1;
		g[v]=g[v]*c[now][siz[v]-1]%MOD;
		dfs2(v,u);
	}
}
void dfs3(ll u,ll fa){
	dp[u][1][u]=f[u];
	for(int i=head[u];i;i=e[i].nxt){
		ll v=e[i].to;
		if(v==fa){
			continue;
		}
		dfs3(v,u);
		ll now=0,num=1;
		for(int j=head[u];j;j=e[j].nxt){
			ll tv=e[j].to;
			if(tv==fa||tv==v){
				continue;
			}
			now+=siz[tv];
			num=num*f[tv]%MOD*c[now][siz[tv]]%MOD;
		}
		for(int j=1;j<=siz[v];j++){
			for(int k=1;k<=n;k++){
				for(int l=1;l<=siz[u]-siz[v];l++){
					dp[u][j+l][k]=(dp[u][j+l][k]+dp[v][j][k]*num%MOD*c[j+l-2][j-1]%MOD*c[siz[u]-j-l][siz[v]-j]%MOD)%MOD;
				}
			}
		}
	}
	for(int i=1;i<=siz[u];i++){
		for(int j=1;j<=n;j++){
			sum[u][i][j]=(sum[u][i][j-1]+dp[u][i][j])%MOD;
		}
	}
	for(int i=1;i<=n;i++){
		ans=(ans+abs(u-i)*dp[u][2][i]%MOD*g[u]%MOD)%MOD;
	}
	for(int l=head[u];l;l=e[l].nxt){
		ll v=e[l].to;
		if(v==fa){
			continue;
		}
		for(int r=head[u];r;r=e[r].nxt){
			ll tv=e[r].to;
			if(tv==fa||tv==v){
				continue;
			}
			ll num=0;
			for(int i=1;i<=siz[v];i++){
				for(int j=1;j<=siz[tv];j++){
					ll now=c[i+j-2][i-1]*c[siz[v]+siz[tv]-i-j][siz[v]-i]%MOD;
					for(int k=1;k<=n;k++){
						num=(num+dp[v][i][k]*now%MOD*sum[tv][j][k]%MOD*k%MOD)%MOD;
						num=(num+dp[tv][j][k]*now%MOD*(sum[v][i][n]-sum[v][i][k]+MOD)%MOD*(MOD-k)%MOD)%MOD;
					}
					for(int k=1;k<=n;k++){
						num=(num+dp[tv][j][k]*now%MOD*sum[v][i][k]%MOD*k%MOD)%MOD;
						num=(num+dp[v][i][k]*now%MOD*(sum[tv][j][n]-sum[tv][j][k]+MOD)%MOD*(MOD-k)%MOD)%MOD;
					}
				}
			}
			ll now=siz[v]+siz[tv]-1;
			for(int i=head[u];i;i=e[i].nxt){
				ll ttv=e[i].to;
				if(ttv==fa||ttv==v||ttv==tv){
					continue;
				}
				now+=siz[ttv];
				num=num*f[ttv]%MOD*c[now][siz[ttv]]%MOD;
			}
			ans=(ans+num*g[u]%MOD)%MOD;
		}
	}
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin>>n>>r;
	init();
	for(int i=2;i<=n;i++){
		ll u,v;
		cin>>u>>v;
		add_edge(u,v);
		add_edge(v,u);
	}
	dfs1(r,0);
	g[r]=1;
	dfs2(r,0);
	dfs3(r,0);
	cout<<ans;
}
```

> 外面真是寂静的一天。
