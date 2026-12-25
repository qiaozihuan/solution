# 题意

[题目传送门](https://www.luogu.com.cn/problem/P7324)

# 分析

## 部分分做法

既然给定了一个表达式，首先会想到表达式树。于是我们先建树。

我们考虑一个子树返回的值是一个 $x_i$，而到底返回哪个 $x_i$ 只和 $\{x_{0 \sim 9}\}$ 这十个元素的大小关系有关。由此，一个比较 trivial 的想法是：

>枚举一个 $1 \sim 10$ 的排列 $p$（下标 $0 \sim 9$），表示 $x_i$ 是十个数里第 $p_i$ 大的数。对于每个排列，考虑求解 dp：
>
>设 $f_{u,0 \sim 9}$ 表示 $u$ 子树返回 $x_{0 \sim 9}$ 的方案数。这里的“方案”指将问号变成 $<$ 或 $>$ 的方案。
>
>在询问的时候直接判断当前属于哪个排列的答案，然后就可以用 $f_{rt,0 \sim 9}$ 快速更新答案。

这样的时间复杂度是 $\mathcal O(m! \times |E| \times m)$，显然过不了。另一个想法是不用预处理，直接算，时间复杂度是 $\mathcal O(n \times |E| \times m)$ 级别的，能小一些，但也不足以通过本题。

## 正解

用到等量代换的经典形式

$$v=\sum\limits_{i \in \mathbb{N}^*}[v \ge i]$$

假设每次给定的 $\{x_{0 \sim 9}\}$ 是一个 $0$ 到 $9$ 的排列，那么 $\text{ans}$ 的取值显然只有 $0$ 到 $9$，那么有

$$\begin{aligned}
\sum_{P}\text{ans}&=\sum_{P}\sum\limits_{i=1}^9[\text{ans} \ge i]\\
&=\sum_{i=1}^9 \sum\limits_{P} [\text{ans} \ge i]
\end{aligned}$$

其中 $P$ 是一种将所有问号变成 $<$ 或 $>$ 的方案。由于我们上面假定了 $x$ 是一个排列，所以我的式子是 $\sum\limits_{P}[\text{ans} \ge i]$；而如果不是这样，那么我的式子就变成了 $\sum\limits_{P}[\text{ans} \ge x_i] \times (x_i-x_j)$，其中 $x_j$ 是比 $x_i$ 小的数中最大的数。

考虑如何计算 $\sum\limits_{P}[\text{ans} \ge x_i]$。我们只需要把 $x_u \leftarrow [x_u \ge x_i]$ 就可以了。

这个东西是可以支持询问的。

> 举例：$x=\{5,10,8\}$，答案即
>
> $$\sum\limits_{P}[\text{ans}\ge 5] \times 5 \\+ \sum\limits_{P}[\text{ans} \ge 8] \times(8-5)\\+\sum\limits_{P}[\text{ans}\ge 10]\times(10-8)$$
>
> 这个东西的正确性，读者自证不难。

所以每次枚举一个二进制数 $S$，表示每个 $[x_u \ge x_i]$ 的取值。我们就可以重新设计 dp：

> 令 $f_{u,0/1}$ 表示 $u$ 子树返回值为 $0/1$ 的方案数。这里的“方案”同上。
>
> 最终 $f_{rt,1}$ 即为所求。

具体（形式化地）怎么做呢？

> 1. 给 $x$ 排序。
> 2. 遍历 $x$，假设当前遍历的是 $x_i$。
> 3. 将 $\ge x_i$ 的数赋值为 $1$，否则赋值为 $0$。
> 4. 构造二进制数 $S$ 表示 $x$ 值的序列。
> 5. 获取 $S$ 对应的 $f_{rt,1}$。

所以现在的复杂度 $\mathcal O(2^{m} \times |E| \times m)$，足以通过此题。

## dp 转移

上面的状态设计搬下来：

> 令 $f_{u,0/1}$ 表示 $u$ 子树返回值为 $0/1$ 的方案数。这里的“方案”同上。
>
> 最终 $f_{rt,1}$ 即为所求。

设 $\text{op}_u$ 表示当前 $u$ 结点代表的操作符。

1. $\text{op}_u$ 是 $<$

$f_{u,0}$ 的出现意味着两个子树必须存在一个返回 $0$；$f_{u,1}$ 的出现意味着两个子树都要返回 $1$。

2. $\text{op}_u$ 是 $>$

$f_{u,1}$ 的出现意味着两个子树必须存在一个返回 $1$；$f_{u,0}$ 的出现意味着两个子树都要返回 $0$。

3. $\text{op}_u$ 是 $?$

是上述两个的结合体，累加起来。

# code

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;

const int N=50005,M=11,p=1e9+7;
int n,m,cnt,lch[N],rch[N];
int a[M][N],dp[N][2],ans[1025];
char op[N];
string s;

struct item{
	int val,id;
	bool operator<(const item&rhs)const{
		return val<rhs.val;
	}
}node[M];

int build(int l,int r){
	int u=0,c=-1,level=0;
	if(l==r){
		u=++cnt;
		lch[u]=rch[u]=0;
		op[u]=s[l-1];
		return u;
	}
	for(int i=l;i<=r;i++)
		switch(s[i-1]){
			case'(':level++;break;
			case')':level--;break;
			case'<':case'>':case'?':if(!level)c=i;break;
		}
	if(c<0)return build(l+1,r-1);
	u=++cnt;
	op[u]=s[c-1];
	lch[u]=build(l,c-1);
	rch[u]=build(c+1,r);
	return u;
}

void dfs(int u,int S){
	if(lch[u]==0&&rch[u]==0){
		int num=op[u]^48;
		if((S>>num)&1)dp[u][0]=0,dp[u][1]=1;
		else dp[u][0]=1,dp[u][1]=0;
		return;
	}
	dfs(lch[u],S);
	dfs(rch[u],S);
	if(op[u]=='<'){
		dp[u][0]=(dp[lch[u]][0]*(dp[rch[u]][0]+dp[rch[u]][1])%p
			+dp[lch[u]][1]*dp[rch[u]][0]%p)%p;
		dp[u][1]=dp[lch[u]][1]*dp[rch[u]][1]%p;
	}else if(op[u]=='>'){
		dp[u][1]=(dp[lch[u]][1]*(dp[rch[u]][0]+dp[rch[u]][1])%p
			+dp[lch[u]][0]*dp[rch[u]][1]%p)%p;
		dp[u][0]=dp[lch[u]][0]*dp[rch[u]][0]%p;
	}else{
		dp[u][0]=(dp[lch[u]][0]*(dp[rch[u]][0]+dp[rch[u]][1])%p
			+dp[lch[u]][1]*dp[rch[u]][0]%p)%p;
		dp[u][1]=dp[lch[u]][1]*dp[rch[u]][1]%p;
		dp[u][1]+=(dp[lch[u]][1]*(dp[rch[u]][0]+dp[rch[u]][1])%p
			+dp[lch[u]][0]*dp[rch[u]][1]%p)%p;
		dp[u][0]+=dp[lch[u]][0]*dp[rch[u]][0]%p;
	}
}

signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cin>>n>>m;
	for(int i=0;i<m;i++)
		for(int j=1;j<=n;j++)
			cin>>a[i][j];
	cin>>s;
	int len=s.size();
	int rt=build(1,len);
	for(int S=1;S<1<<m;S++){
		dfs(rt,S);
		ans[S]=dp[rt][1];
	}
	int ret=0;
	for(int j=1;j<=n;j++){
		int S=(1<<m)-1;
		for(int i=0;i<m;i++)
			node[i+1]={a[i][j],i};
		sort(node+1,node+m+1);
		for(int k=1;k<=m;k++){
			(ret+=(node[k].val-node[k-1].val)*ans[S]%p)%=p;
			S^=1<<node[k].id;
		}
	}
	cout<<ret;
}
```
