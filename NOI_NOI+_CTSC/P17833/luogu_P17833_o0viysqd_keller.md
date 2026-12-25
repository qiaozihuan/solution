考场上把整个大体框架和 DP 都推完了，结果漏了 `last[i - 1] >= lst - 1` 的情况，少写三行 `if` 直接挂飞……赛后把这三行补上瞬间就过了，破防了，写篇题解纪念一下。

这题维护 BFS 层右端点状态倒着 DP 就行。预处理 `last` 其实直接写个双指针就是严格 $\mathcal{O}(n)$ 的，不过考场上偷懒直接莽了个 `upper_bound`，反正是 $\mathcal{O}(n \log n)$ 也能稳过，就懒得改了。

### 思路

对于 $u < v$ 的点对 $(u, v)$，最短路一定不会折返。因为一旦出现折返，折返点前后的两个点一定可以直接相连，从而少走一步。所以我们只需要考虑一直向右走的路径。

记 $r_i = \text{last}_i = \max\{j : x_j - x_i \le d\}$，表示从 $i$ 一步能走到的最右位置。如果当前 BFS 层的最右端点是 $i$，那么下一层的点集就是区间 $[i + 1, r_i]$。

注意到一个很关键的单调性：**同一层内，越靠右的点能到达它的前驱越少，最短路径数也就越少（即同层路径数从左到右单调不增）。** 如果某一层的最右点都已经有不少于 $3$ 条最短路，那整层所有点都至少有 $3$ 条，往后就再也不可能出现恰好 $2$ 条最短路的点了。因此，我们只需要盯着每一层最右边几个点的状态即可。

先对每个位置 $i$ 预处理两个东西：

1. 用 $\text{type}_i$ 记录当这一层右端点为 $i$ 时，下一层的最右点 $r_i$ 有几个来自当前层的前驱：
   * $\text{type}_i = 1$：$r_{i-1} < r_i$，只有 $i$ 能走到 $r_i$；
   * $\text{type}_i = 2$：$r_{i-2} < r_{i-1} = r_i$，恰好 $i-1, i$ 能走到 $r_i$；
   * $\text{type}_i = 3$：$r_{i-2} = r_{i-1} = r_i$，至少有三个前驱；
   * $\text{type}_i = 4$：$r_i = i$，无法向右走，没有下一层。
2. 用 $\text{val}_{i, 1}$ 和 $\text{val}_{i, 2}$ 分别表示下一层中“仅有 $i$ 这 $1$ 个前驱”和“恰好有 $i-1, i$ 这 $2$ 个前驱”的点数：
   $$\text{val}_{i, 1} = r_i - \max(i, r_{i-1})$$
   $$\text{val}_{i, 2} = \max(0, r_{i-1} - \max(i, r_{i-2}))$$

### DP 转移

令 $v = r_i$。设 $\text{dp}_{i, 0/1}$ 表示当前层右端点为 $i$，扩展出以 $v$ 为右端点的下一层后，**再往后的所有层**里还能产生多少个合法终点（下一层本身的贡献另外算）：
* $\text{dp}_{i, 0}$：下一层最右点 $v$ 恰好有 $1$ 条最短路。此时下一层只有一条路的区间就是 $[\max(i, r_{i-1}) + 1, v]$，其余点至少有 $2$ 条。
* $\text{dp}_{i, 1}$：下一层最右点 $v$ 恰好有 $2$ 条最短路（同层其余点也都至少有 $2$ 条）。

先看特殊情况：若 $v = i + 1$，说明下一层只有 $v$ 这一个点，所有路径都得经过它，直接继承：
$$\text{dp}_{i, 0} = \text{dp}_{v, 0}, \quad \text{dp}_{i, 1} = \text{dp}_{v, 1} + \text{val}_{v, 1}$$

当 $v \ge i + 2$ 时，先看 $\text{dp}_{i, 1}$：因为 $v$ 已经有 $2$ 条路了，再下一层里只有“仅由 $v$ 走到”的点才能保持恰好 $2$ 条路，直接贡献 $\text{val}_{v, 1}$。若 $\text{type}_v = 1$，新层的最右点依然只有 $2$ 条路，可以接上 $\text{dp}_{v, 1}$；否则最右点路径数超过 $2$，后续贡献为 $0$：
$$\text{dp}_{i, 1} = \text{val}_{v, 1} + \begin{cases} \text{dp}_{v, 1}, & \text{type}_v = 1 \\ 0, & \text{otherwise} \end{cases}$$

再看 $\text{dp}_{i, 0}$：
* 如果 $r_{i-1} < v - 1$，说明 $v - 1$ 和 $v$ 都只有 $1$ 条路。那么再下一层里恰好由 $v-1, v$ 走到的点就会凑出 $1 + 1 = 2$ 条路，贡献 $\text{val}_{v, 2}$，然后再根据 $\text{type}_v$ 决定新层最右点是 $1$ 条还是 $2$ 条路：
  $$\text{dp}_{i, 0} = \text{val}_{v, 2} + \begin{cases} \text{dp}_{v, 0}, & \text{type}_v = 1 \\ \text{dp}_{v, 1}, & \text{type}_v = 2 \\ 0, & \text{type}_v \in \{3, 4\} \end{cases}$$
* **考场就这玩意没写：** 如果 $r_{i-1} \ge v - 1$，说明这一层里只有 $v$ 是 $1$ 条路，而 $v - 1$ 已经至少有 $2$ 条路了！这时候同时能被 $v - 1$ 和 $v$ 走到的点至少会有 $2 + 1 = 3$ 条路，$\text{val}_{v, 2}$ 就不能算进答案了。只有当 $\text{type}_v = 1$ 时，新层最右点仅由 $v$ 转移过来、保持 $1$ 条路，才能继续接上 $\text{dp}_{v, 0}$：
  $$\text{dp}_{i, 0} = \begin{cases} \text{dp}_{v, 0}, & \text{type}_v = 1 \\ 0, & \text{otherwise} \end{cases}$$

最后统计每个起点 $i$ 的答案 $\text{ans}_i$。从 $i$ 出发的第一层是 $[i + 1, v]$，这一层所有点都只有 $1$ 条路：
* 若 $v = i + 1$，第一层只有一个点，显然 $\text{ans}_i = \text{ans}_v$；
* 若 $v \ge i + 2$，第一层末尾两个点都只有 $1$ 条路，直接套用上面 $\text{dp}_{i, 0}$ 的常规转移即可（即 $\text{val}_{v, 2}$ 加上对应 $\text{type}_v$ 的 DP 值）。

所有转移都只依赖更大的下标，从 $n$ 到 $1$ 倒序扫一遍即可。注意多测清空和换行（交题时可以把 `endl` 换成 `'\n'` 防卡常）。

### 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const ll N=2e6+10;
int last[N];
ll x[N],n,d,type[N],val[N][3],dp[N][2],ans[N];
ll t,c;
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	cin>>c>>t;
	while(t--){
		cin>>n>>d;
		for(int i=1;i<=n;i++){
			last[i]=0;
			type[i]=0;
			val[i][1]=val[i][2]=0;
			ans[i]=0;
			dp[i][0]=dp[i][1]=0;
		}
		for(int i=1;i<=n;i++) cin>>x[i];
		for(int i=1;i<=n;i++){
			if(x[i]+d>=x[n]) last[i]=n;
			else last[i]=upper_bound(x+1,x+n+1,x[i]+d)-x-1;
		}
		for(int i=2;i<=n;i++){
			if(last[i]==i){
				type[i]=4;
				continue;
			}
			if(last[i-1]!=last[i]) type[i]=1;
			else if(last[i-2]!=last[i]) type[i]=2;
			else type[i]=3;
		}
		for(int i=2;i<=n-1;i++){
			val[i][1]=last[i]-max(last[i-1],i);
			if(last[i-1]>i){
				val[i][2]=last[i-1]-max(i,last[i-2]);
				val[i][2]=max(val[i][2],0ll);
			}
		}
		for(int i=n;i>=1;i--){
			int lst=last[i];
			if(i+1==last[i]){
				dp[i][0]=dp[lst][0];
				dp[i][1]=dp[lst][1]+val[lst][1];
				continue;
			}
			if(type[lst]==4){
				dp[i][0]=dp[i][1]=0;
			}
			else if(type[lst]==3){
				dp[i][0]=val[lst][2];
				dp[i][1]=val[lst][1];
			}
			else if(type[lst]==2){
				dp[i][0]=dp[lst][1]+val[lst][2];
				dp[i][1]=val[lst][1];
			}
			else if(type[lst]==1){
				dp[i][0]=dp[lst][0]+val[lst][2];
				dp[i][1]=dp[lst][1]+val[lst][1];
			}
			// 考场漏掉的特判：当前层末尾只剩 v 一个点是 1 条最短路
			if(last[i-1]>=lst-1){
				if(type[lst]==1) dp[i][0]=dp[lst][0];
				else dp[i][0]=0;
			}
		}
		for(int i=n;i>=1;i--){
			int lst=last[i];
			if(i+1==lst){
				ans[i]=ans[lst];
				continue;
			}
			if(type[lst]==1) ans[i]=val[lst][2]+dp[lst][0];
			else if(type[lst]==2) ans[i]=val[lst][2]+dp[lst][1];
			else if(type[lst]==3) ans[i]=val[lst][2];
			else ans[i]=0;
		}
		ll sum=0;
		for(int i=1;i<=n;i++) sum+=ans[i];
		cout<<sum<<'\n';
	}
	return 0;
}
