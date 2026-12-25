# Solution

发一个自己的乱搞做法……时间复杂度 $O(nV + V^22^V)$，空间复杂度 $O(nV)$，还算凑合。

如果给定 $i$ 和 $S$ 查询 $j > i$ 且 $a_j \notin S$ 且 $a_{j+1} \notin S$ 能做到 $O(V)$ 的，那么就可以降为 $O(nV + V 2^V)$。但是我没想到啥好办法 /kel

-------

如果确定了哪些人被选中了，那么 $k$ 就是对应序列的最长严格下降子序列的长度（Dilworth 定理）。

类似 [P4484](https://www.luogu.com.cn/problem/P4484) 的套路，我们将一般 DP 中“$dp_j$ 表示长度为 $j$ 的最长下降子序列最后一个数的最大值”状压。

那么确定哪些人被选中之后，我们维护 $dp$ 数组对应状压结果 $S$。每次插入一个数 $v$：

- 如果 $v \in S$，没有变化；
- 否则，删去 $u \in S$ 且 $u<v$ 的最大的 $u$，并加入 $v$。

-------

考虑 $S_i$ 的变化（$S_i$ 指的是加入了前 $i$ 个数的 $S$ 的结果）。贪心的，我们应当求出 $f_S$ 表示最大的 $id$，使得 $id$ 之前的数能通过选或不选（$id$ 必须选）使得到 $id$ 处 $S_{id} = S$，且恰好这个位置变成了 $S_{id}$。显然这个东西具有单调性（贪心单调性。因为 $S$ 的变化必然导致问题变得不优。这个事情越远越好。）

考虑转移。我们在 $f_S$ 的基础上，枚举下一个不属于 $S$ 的数，即下一个变化点，设为 $v$。我们要找到 $> f_S$ 的第一个位置 $j$，使得 $a_j$ 和 $a_{j+1}$ 都不在 $S$ 中（因为他们必须有一个被选入，就一定会让 $S$ 变化）。

这样 $v$ 应该放在 $\le j+1$ 的最大的 $p$ 使得 $a_p=v$。利用 $v$ 更新 $S$ 加入 $v$ 之后的 $f_{S'}$。

特别地，如果这样的 $j$ 不存在，可以直接用来更新答案。

```cpp
#include<bits/stdc++.h>
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=5e6+10;
int n,ans,a[MAXN],pre[MAXN][22],occ[MAXN],dp[(1<<21)+10],Nxt[MAXN][22],nnxt[MAXN][22];
int main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n,ans=22;
	ffor(i,1,n) cin>>a[i];
	ffor(i,1,n) {
		occ[a[i]]=i;
		ffor(j,1,21) pre[i][j]=occ[j];
	}
	ffor(i,1,21) occ[i]=Nxt[n+1][i]=n+1;
	roff(i,n,1) {
		int lst=occ[a[i]];
		occ[a[i]]=i;
		ffor(j,1,21) Nxt[i][j]=occ[j];
		if(lst==n+1) ffor(p,1,21) nnxt[i][p]=n;
		else ffor(p,1,21) nnxt[i][p]=nnxt[lst][p];
		nnxt[i][a[i+1]]=i;
	}
	memset(dp,-1,sizeof(dp));
	dp[0]=0;
	ffor(pc,0,ans) {
		ffor(i,0,(1<<21)-1) if(__builtin_popcount(i)==pc) if(dp[i]!=-1) {
			int nxt=n;
			ffor(j,1,21) if(!(i&(1<<j-1))) {
				int pos=Nxt[dp[i]+1][j];
				if(pos!=n+1) ffor(k,1,21) if(!(i&(1<<k-1))) nxt=min(nxt,nnxt[pos][k]);
			}
			if(nxt==n) ans=min(ans,pc);
			else {
				nxt++;
				ffor(k,1,21) if(!(i&(1<<k-1))) {
					int v=i;
					roff(psl,k-1,1) if(v&(1<<psl-1)) {v-=(1<<psl-1);break ;}
					v+=(1<<k-1);
					if(pre[nxt][k]>dp[i]) dp[v]=max(dp[v],pre[nxt][k]);
				}
			}
		}
	}
	cout<<ans;
	return 0;
}
```
