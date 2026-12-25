## 题解：P17700 [ICPC 2019 Nanjing R] Chessboard

### 题意

有一个 $n$ 行 $m$ 列的棋盘。从任意一个格子开始粉刷，每次移动到相邻的未粉刷格子，直到所有格子都被粉刷。

粉刷过程中，因为最终所有格子都要被粉刷，因此题目给定的条件实际上等价于在任意时刻，任意两个已粉刷格子之间，只经过已粉刷格子的最短路径长度，都等于它们在完整棋盘上的最短距离（即曼哈顿距离）。

求满足条件的粉刷策略数，对 $10^9+7$ 取模。

### 考场思路

首先看到 $1\le T\le10^5,1\le n,m\le 10^6$ 的数据范围，再加上“网格”“路径条数”和其对限制的描述以及只给定 $n,m$ 没有给定每个格子是什么、有没有障碍物这类的条件就基本锁定这是道数学题。

然后我们来看如下的情况（红色表示已被刷过，白色为没有）：

![](https://cdn.luogu.com.cn/upload/image_hosting/hzajef4t.webp)

我们发现，如果出现左右已粉刷、中间未粉刷的情况，那么左右两个已粉刷格子之间只经过已粉刷格子的最短路径长度会大于它们的曼哈顿距离，这已经违反了我们的条件，因此这种情况不能出现。

也就是说，我们在任何时间都不容许当前已被刷过格子的集合里出现“凹”边，必须时刻保持类似于 **“凸多边形”** 的状态。

因此，如果我们反过来考虑，每次从已经被刷过的格点集合里删除一个点，那么这个点一定是集合“角”上的点，也就是类似于下图被红圈圈起的点：

![](https://cdn.luogu.com.cn/upload/image_hosting/uamvd9lq.webp)

也正因此，如果我们进行反过来考虑的倒叙删除操作，在最开始时只能删除四个角之一。因此我们只需要计算终点为某个角时的方案数，再乘以 $4$。

接下去我们从 $(1,1)$ 开始考虑：

首先我们删除了 $(1,1)$。接下去我们可以选择删除 $(1,2)$ 或者 $(2,1)$。

然后我们惊奇地发现，为了不破坏凸性，我们必须沿着那一行或那一列一直删到底！如图所示：

![](https://cdn.luogu.com.cn/upload/image_hosting/9m088kcc.webp)

这就相当于：我们每次进行可以自由选择的删除操作时，都等同于我们直接删除了一整行/列！

答案显而易见了！

### 正解思路

我们一共有 $n$ 行 $m$ 列，无论从哪个角开始删除，固定哪个点为终点，最终都会留下 $1$ 行 $1$ 列，因此我们需要删除 $n-1$ 行和 $m-1$ 列，总共进行 $n-1+m-1=n+m-2$ 次删除操作，可选的方案数便是：

$$
\binom{n+m-2}{n-1}
$$

最终答案则是：

$$
\text{ans} = 4 \times \binom{n+m-2}{n-1} \bmod (10^9+7)
$$

这个式子可以通过预处理阶乘和阶乘逆元来做到 $O(1)$ 查询。

然后我们发现刚刚讨论的都是 $n\ge2,m\ge2$ 的情况，因此我们需要特判一些情况：

1. $n=1,m=1$：这时只有一个点可以删除，只有一种方案
2. $n=1$ 或 $m=1$，且 $(n,m)\ne(1,1)$：此时网格是一条线，我们只能选择从一端删除到另一端，方案数为 $2$

总结表达式为：

$$
\operatorname{ans}=
\begin{cases}
1, & n=m=1,\\[4pt]
2, & n=1 \text{ 或 } m=1,(n,m)\ne(1,1),\\[4pt]
4\times\dbinom{n+m-2}{n-1}\bmod (10^9+7), & n>1 \text{ 且 } m>1.
\end{cases}
$$

### 代码

:::info[code]
```cpp
#include<bits/stdc++.h>
#define ls(u) ((u)<<1)
#define rs(u) (((u)<<1)|1)
#define lowbit(x) (x&-x)
#define fi first
#define se second
#define pct(x) __builtin_popcount(x)
#define ump unordered_map<int,int>
using namespace std;
typedef long long ll;
typedef pair<int,int> PII;
const ll N=2e6+5;								//需要预处理到n+m-2，也就是2e6
const ll mod=1e9+7;
ll n,m,fact[N],inv_fact[N];
ll qpow(ll a,ll b){								//快速幂模板
	ll res=1;
	while(b){
		if(b&1)res=(res*a)%mod;
		a=(a*a)%mod;
		b/=2;
	}
	return res;
}
void init(){									//预处理阶乘和阶乘逆元
	fact[0]=1;
	for(int i=1;i<N;i++)fact[i]=(fact[i-1]*i)%mod;
	inv_fact[N-1]=qpow(fact[N-1],mod-2);
	for(int i=N-2;i>=0;i--)inv_fact[i]=(inv_fact[i+1]*(i+1))%mod; 
}
ll C(ll n,ll m){								//O(1)获取组合数 
	if(m==0||m==n)return 1;
	else return fact[n]*inv_fact[m]%mod*inv_fact[n-m];
}
void solve(){
	cin>>n>>m;
	if(n==1&&m==1)cout<<"1\n";					//情况1：n=m=1 
	else if(n==1||m==1)cout<<"2\n";				//情况2：n=1或m=1，(n,m)≠(1,1) 
	else cout<<4*C(n+m-2,n-1)%mod<<"\n";		//情况3：n≥1，m≥1 
}
int main(){
	init();
	int T;
	cin>>T;
	while(T--)solve();
	return 0;
}
```
:::

### 复杂度分析

预处理阶乘和逆元的时间复杂度为 $O(N)$，其中 $N=2\times 10^6$。

每组测试数据只需一次组合数查询，时间复杂度 $O(1)$，$T$ 次查询 $O(T)$，总时间复杂度为 $O(N+T)$。

空间则需要预处理阶乘和逆元，空间复杂度为 $O(N)$。
