## 题解：P14090 [ICPC 2023 Seoul R] Lucky Draws

[题目传送门](https://www.luogu.com.cn/problem/P14090)

[更好的阅读体验](https://www.luogu.com.cn/article/hbvesu6w)

### 题目分析

注意到本题**存在最优解使得每个点都在某个区间的右端点上**，这个结论比较显然，若不懂可查看以下证明。

::::info[证明]
假设有一个最优选点方案，其中存在一个点 $x$ 不是任何区间的右端点。我们找到所有大于等于 $x$ 的区间右端点的最小值 $B'$（如果 $x$ 大于所有右端点，则取最大右端点）。  

对于任意原来被 $x$ 覆盖的区间 $[A, B]$，有 $A \le x \le B$。因为 $B$ 是右端点，且 $B' \le B$（因为 $B'$ 是不小于 $x$ 的最小右端点，而 $B \ge x$ 且是右端点，故 $B' \le B$），所以 $A \le B' \le B$，即 $B'$ 仍在该区间内。  

因此，将 $x$ 替换为 $B'$ 后，覆盖的区间**不会变少**。如果 $B'$ 已经被选中，则点数可减少；若未选，替换后覆盖集不降。重复此操作直至所有点均为右端点。

综上，存在最优解只选右端点。
::::

根据刚刚得出的结论，我们只需要将所有区间的右端点作为候选点（用数组 $X_i$ 表示）。

考虑使用动态规划，设 $dp_{j,i}$ 表示已经选了 $j$ 个点，最后一个点恰好选在 $X_i$ 时，**能够覆盖的最大区间数**。

考虑初始化，对每个队伍区间 $[A,B]$，用差分数组求出每个候选点 $X_i$ 单独能覆盖的区间数 $cov_i$。 

令 $dp_{1,i} = cov_i$ 即可。

::::info[为啥这么初始化]

只选一个数字 $X_i$ 时，能获奖的队伍就是所有满足 $A \le X_i \le B$ 的区间，恰好是 $cov_i$ 支。  
这就是覆盖数 DP 的边界：从只选一个点开始，后续每多选一个点，都是在这个基础上增加覆盖。

::::

接下来思考如何转移，由于从 $dp_{j-1,p}$ 转移到 $dp_{j,i}$（$p < i$）时，新增的区间必须满足：

- 在 $p$ 处未被覆盖（即左端点 $A > X_p$）；

- 能被 $X_i$ 覆盖（即 $A \le X_i \le B$）。

记 $cnt(p,i)$ 为满足 $A \in (X_p,\,X_i$ 且 $B \ge X_i$ 的区间个数，则有：

$$
dp_{j,i} = \max_{1 \le p < i} \big( dp_{j-1,p} + cnt(p,i) \big)
$$


### 如何优化

由于直接枚举转移点 $p$ 需要 $O(m)$ 扫描，而每次转移要计算 $cnt(p,i)$ 又需要 $O(n)$ 检查所有区间。

单层 DP 的复杂度为 $O(m^2 n)$，总复杂度 $O(K m^2 n)$，无法接受。

考虑优化，注意到转移方程中，最难算的部分是 $cnt(p,i)$，它依赖于两个变量 $p$ 和 $i$，无法预先固定下来。

考虑使用线段树来维护 $dp_{j-1,p}+cnt(p,i)$ 的当前值，扫到 $i$ 时直接查 $[1,i-1]$ 的区间最大值，$O(\log m)$ 完成一次转移，同时还能实现 $cnt(p,i)$ 的动态更新。

使用该优化后每轮 DP 扫描 $m$ 个候选点，处理共 $O(n)$ 个事件，每次事件做一次线段树区间修改 $O(\log m)$，单轮 $O(n\log m)$，总共 $K$ 轮，因此总复杂度为 $O(Kn\log n)$。

同时因为转移只依赖上一层，因此可以使用滚动数组进行优化。

### 代码实现

**代码：**

```cpp
//P14090 [ICPC 2023 Seoul R] Lucky Draws
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define emdl '\n'
typedef long long ll;
const int MAXN=1e4+5;
const ll INF=1e18;

struct node{
	int l,r;
	int mx;//区间最大值
	int add;//懒标记（区间加）
}tr[MAXN<<2];

int n,K,m;
int a[MAXN],b[MAXN],X[MAXN];//X:排序去重后的候选右端点
int cov[MAXN],dp[MAXN],newdp[MAXN];//dp/newdp:当前层/下一层的最大覆盖数
vector<int> add_ev[MAXN],rem_ev[MAXN];//在 i 处激活/撤销的区间左端点对应位置

void pushup(int p){
	#define lc p<<1
	#define rc p<<1|1

	tr[p].mx=max(tr[lc].mx,tr[rc].mx);

	#undef lc
	#undef rc
	return;
}

void pushdown(int p){
	#define lc p<<1
	#define rc p<<1|1

	if(tr[p].add){
		tr[lc].mx+=tr[p].add;
		tr[rc].mx+=tr[p].add;
		tr[lc].add+=tr[p].add;
		tr[rc].add+=tr[p].add;
		tr[p].add=0;
	}

	#undef lc
	#undef rc
	return;
}

void build(int p,int l,int r,int w[]){
	#define lc p<<1
	#define rc p<<1|1

	tr[p]={l,r,w[l],0};
	if(l==r) return;

	int mid=l+r>>1;
	build(lc,l,mid,w);
	build(rc,mid+1,r,w);
	pushup(p);

	#undef lc
	#undef rc
	return;
}

void change(int p,int l,int r,int k){
	#define lc p<<1
	#define rc p<<1|1

	if(l<=tr[p].l && r>=tr[p].r){
		tr[p].mx+=k;
		tr[p].add+=k;
		return;
	}
	pushdown(p);

	int mid=tr[p].l+tr[p].r>>1;
	if(l<=mid) change(lc,l,r,k);
	if(r>mid) change(rc,l,r,k);
	pushup(p);

	#undef lc
	#undef rc
	return;
}

int check(int p,int l,int r){
	if(l<=tr[p].l && r>=tr[p].r) return tr[p].mx;

	#define lc p<<1
	#define rc p<<1|1

	pushdown(p);

	int mid=tr[p].l+tr[p].r>>1;
	int res=-INF;
	if(l<=mid) res=max(res,check(lc,l,r));
	if(r>mid) res=max(res,check(rc,l,r));

	#undef lc
	#undef rc
	return res;
}

signed main(){
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);

	cin>>n>>K;
	for(int i=1;i<=n;i++){
		cin>>a[i]>>b[i];
		X[++m]=b[i];//收集所有右端点
	}
	sort(X+1,X+m+1);
	m=unique(X+1,X+m+1)-X-1;//去重后候选点个数

	//差分求单点覆盖数 + 预处理事件
	for(int i=1;i<=n;i++){
		int L=lower_bound(X+1,X+m+1,a[i])-X;//第一个 ≥A 的候选点
		int R=upper_bound(X+1,X+m+1,b[i])-X-1;//最后一个 ≤B 的候选点
		if(L<=R){
			cov[L]++; cov[R+1]--;//差分标记覆盖次数
			int posA=lower_bound(X+1,X+m+1,a[i])-X;//左端点对应的候选点位置
			if(posA>1){
				int lim=posA-1;//影响的前缀右端点：p < posA
				add_ev[L].push_back(lim);//在 L 处激活：给 [1,lim] +1
				rem_ev[R+1].push_back(lim);//在 R+1 处撤销：给 [1,lim] -1
			}
		}
	}

	//初始化第一层 DP
	for(int i=1;i<=m;i++){
		cov[i]+=cov[i-1];//前缀和得到 cov[i]
		dp[i]=cov[i];//dp[1][i] = 只选 X[i] 的覆盖数
	}

	int ans=0;
	for(int i=1;i<=m;i++) ans=max(ans,dp[i]);//K=1 时直接取最大
	if(K==1){
		cout<<ans<<emdl;
		return 0;
	}

	int rounds=min(K,m);//最多选 m 个点
	for(int j=2;j<=rounds;j++){
		build(1,1,m,dp);//线段树初始化为上一层的 dp 值

		for(int i=1;i<=m;i++) newdp[i]=-INF;//下一层初始化为极小值

		for(int i=1;i<=m;i++){
			//处理事件：激活或撤销区间贡献
			for(auto &lim:add_ev[i]) if(lim>=1) change(1,1,lim,1);
			for(auto &lim:rem_ev[i]) if(lim>=1) change(1,1,lim,-1);

			if(i>1){
				int val=check(1,1,i-1);//查询 max_{p<i} (dp[p] + 活跃贡献)
				if(val>-INF) newdp[i]=val;//更新当前状态
			}
		}

		for(int i=1;i<=m;i++) dp[i]=newdp[i];//滚动到下一层
	}

	ans=0;
	for(int i=1;i<=m;i++) ans=max(ans,dp[i]);//最终答案
	cout<<ans<<emdl;

	return 0;
}
```

::::info[AI 使用说明]

由于本人表达不够清晰，所以使用了 AI 进行润色，另外，题解代码的注释部分由 AI 生成。

::::
