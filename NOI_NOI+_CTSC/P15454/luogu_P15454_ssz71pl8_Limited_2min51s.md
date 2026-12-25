### Description

有一棵以 $1$ 为根的树，初始所有节点权值为 $0$。

我们可以进行若干次操作。每次操作可以选择一个点 $i$，并花费 $C_i$ 的代价把从根节点 $1$ 到 $i$ 的整条路径上的所有点的权值加一。

对于一个点 $u$，我们假设最后点 $u$ 的权值是 $L_u$，那么这个点可以照亮满足 $dis(u,v)<L_u$ 的所有点 $v$。我们要选择若干个点并执行操作（可以重复选择），使得树上每个点都被照亮的同时付出的总代价最小。

$2\le n\le 700$。

### Solution

考虑树形 DP，定义 $dp[v][j][k]$ 表示考虑完 $v$ 的子树后，$L_v=j$，还有一个距离为 $k$ 的覆盖需求需要交给 $v$ 的父亲解决，这种情况下的最小花费。

由于题目保证 $p_i\le i$，即父亲编号一定小于儿子，因此我们从 $n\to 1$ 倒序处理。接下来讲讲怎么合并儿子。

假设当前处理到 $v$，儿子为 $u$。

- 如果 $L_v=j$，且 $L_u=x$，那么合并后 $L_v=j+x$。

- 从 $v$ 转移到儿子会多走一条边，因此儿子需要处理的距离减一。

- 所以有转移方程如下（此处令 $g$ 是旧 DP 数组，$f$ 是新 DP 数组，二者含义不变）
  $$
  f[j+x][k]=\min(f[j+x][k],g[v][j][k]+g[u][x][\max(k-1,0)])
  $$

然后考虑如何对一个点进行操作。如果在 $v$ 的子树中选一个点进行操作，那么这条路径一定经过 $v$。因此，$L_v$ 加一，而贪心地想，这次选择的点肯定是 $v$ 子树中代价最小的点。于是我们预处理出 $v$ 子树内的最小代价
$$
C_v=\min_{u\in subtree(v)} C_u
$$
那么转移方程如下
$$
f[v][j][k]=\min(f[v][j][k],f[v][j-1][k]+C_v)
$$
并不一定所有需求都要往上传，如果当前 $L_v=j$，对于所有 $k\le j$，都可以直接拿 $v$ 解决；特殊地如果 $v$ 是根，并没有办法往上传，所以只能自己解决。这一部分的转移方程很简单，不多说。

-----

Bonus：我不会分析复杂度，以为这个做法是暴力怎么办

来看代码主要部分。

```cpp
for(int i=0;i<cnt[v];i++){
    int u=e[v][i];
    for(int j=0;j<=h[v];j++){
        for(int k=0;k<=min(h[u],max(h[v],h[u]+1)-j);k++){
            for(int l=0;l<=n;l++){
                f[j+k][l]=min(f[j+k][l],
                    dp[v][j][l]+dp[u][k][max(l-1,0ll)]);
            }
        }
    }
    ...
    h[v]=max(h[v],h[u]+1);
}
```

设 $s_v$ 为 $v$ 的子树大小。合并 $v$ 与儿子 $u$ 的时候，上面代码的 `j` 和 `k` 就是在枚举已经合并的部分和新加入的儿子子树。两个节点只会在第一次被合并到一起时产生贡献，因此所有节点的合并最多只有 $O(n^2)$ 次。

再加上枚举 $l$，总复杂度为 $O(n^3)$，可以通过。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int inf=0x3f3f3f3f3f3f3f3f;
int n,m,c[705],p[705],h[705],fh[705],f[705][705],ans=inf,cnt[705],e[705][705];
vector<vector<int>>dp[705];
signed main(){
	memset(f,0x3f,sizeof(f));
	cin>>n;
	for(int i=1;i<n;i++){
		int u;
		cin>>u;
		p[i]=u;
		e[u][cnt[u]]=i+1;
		cnt[u]++;
	}
	for(int i=1;i<=n;i++){
		cin>>c[i];
	}
	for(int v=n;v>=1;v--){
		int dep=1;
		for(int i=0;i<cnt[v];i++){
			dep=max(dep,h[e[v][i]]+1);
			c[v]=min(c[v],c[e[v][i]]);
		}
		dp[v]=vector<vector<int>>(dep+2,vector<int>(n+2,inf));
		h[v]=1;
		for(int i=1;i<=n;i++){
			dp[v][0][i]=0;
		}
		for(int i=0;i<cnt[v];i++){
			int u=e[v][i];
			for(int j=0;j<=h[v];j++){
				for(int k=0;k<=min(h[u],max(h[v],h[u]+1)-j);k++){
					for(int l=0;l<=n;l++){
						f[j+k][l]=min(f[j+k][l],dp[v][j][l]+dp[u][k][max(l-1,0ll)]);
					}
				}
			}
			h[v]=max(h[v],h[u]+1);
			for(int j=0;j<=h[v];j++){
				for(int k=0;k<=n;k++){
					dp[v][j][k]=f[j][k];
					f[j][k]=inf;
				}
			}
			dp[u].clear();
		}
		for(int j=0;j<=h[v];j++){
			if(j>0){
				for(int k=n;k>=0;k--){
					dp[v][j][k]=min(dp[v][j][k],dp[v][j-1][k]+c[v]);
				}
			}
			for(int k=0;k<=min(j,k);k++){
				if(v==1){
					ans=min(ans,dp[v][j][k]);
				}
				else{
					dp[v][j][0]=min(dp[v][j][0],dp[v][j][k]);
				}
			}
			for(int k=1;k<=n;k++){
				dp[v][j][k]=min(dp[v][j][k],dp[v][j][k-1]);
			}
		}
	}
	cout<<ans<<endl;
	return 0;
} 
```
