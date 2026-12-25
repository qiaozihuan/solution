## 题意描述
有 $n$ 个灯泡，给定初始状态开/关 $c_i$。有 $m$ 个开关，每个开关控制两个灯泡，按下开关时，若这两个灯泡状态相同，可以使它们的状态取反。

求进行任意次操作后灯泡状态方案数。答案对 $10^9+7$ 取模。

$n\le 2\times10^5,m\le 4\times10^5$。

## 引入
像这种与两个元素有关的操作，可以进行图论建模。我们把灯泡看作点，开关看作边。这样我们只需求出每个连通分量的答案，再根据乘法原理全部乘在一起即可。

首先让我们看一道弱化版题目：[Atcoder TKPPC6-2 B. Replace to Order](https://atcoder.jp/contests/tkppc6-2/tasks/tkppc6_2_b)。
> 给定长度为 $n$ 的 `01` 串 $S,T$，对 $S$ 进行任意次操作，每次选择一个子串 `00`（`11`），将其翻转为 `11`（`00`）。求从 $S$ 变成 $T$ 的最小操作次数，无解输出 `-1`。
> 
> $n\le 2\times10^5$。

这其实就是链的情况。首先观察操作后有什么不变量。容易发现 `1` 的数量的奇偶性无论怎么操作都不变。但是这并不充分，例如下面这组数据：
```
S=0011
T=0101
```
显然，无法通过操作从 $S$ 到达 $T$。

继续观察不变量，操作 `00 ↔ 11` 每次发生在一奇一偶两个相邻位置上，而且这两个字符同时取反。如果只看 `1` 的总数，变化是 $+2$ 或 $-2$，所以奇偶性不变，但位置信息丢了。为了保留位置信息，可以把位置分成奇数位、偶数位。

因此设 $F(X)=奇数位\,1\,的数量+偶数位\,0\,的数量$。

更本质地，这其实就是取了交替串 $P=$`010101...`，然后令 $Y=X\operatorname{xor}P$。于是操作就变成了：每次选取 $Y$ 中两个相邻不同字符，并交换它们。所以 $F(X)$ 其实就是 $Y$ 中 `1` 的个数。只要 $Y$ 中 `1` 的个数一致，就能通过若干次操作相互转化。至于方案，贪心匹配即可。

## 题解
现在从链变成了任意图。我们将每个连通分量尝试进行黑白染色，检查是否可以使每个点的颜色 $color_u$ 与相邻顶点不同。令 $a_u=c_u\operatorname{xor}color_u$，一种 $a_u$ 的配置方案唯一对应一种操作后的 $c_u$ 的配置方案。设 $cnta$ 为连通分量的大小，$cnt1$ 为连通分量内 $a_u=1$ 的点数，根据是否是二分图，分类讨论：
* 是二分图：每次操作只能选择 $a_u\neq a_v$ 的边 $(u,v)$，并交换 $a_u,a_v$。$cnt1$ 始终不变。可以任意移动 $a_u=1$ 的点，方案数为 $\binom{cnta}{cnt1}$。
* 不是二分图：对于 $a_u\neq a_v$ 的边 $(u,v)$ 可以交换 $a_u,a_v$，对于 $a_u=a_v$ 的边 $(u,v)$ 可以同时取反 $a_u,a_v$。$cnt1$ 的奇偶性始终不变。所有 $a_u$ 的配置方案数为 $2^{cnta}$，其中 $cnt1$ 与原来奇偶性相同的占一半，因此方案数为 $2^{cnta-1}$。充分性显然，可以先调整 $a_u=1$ 的个数，再调整位置。

时间复杂度 $O(n)$。下面代码中因为我懒得写预处理 $2$ 的幂次所以是 $O(n\log n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define N 200010
#define ll long long
int n,m,c[N],a,b,vis[N],color[N],cnt1,cnta,flag;
vector<int> e[200010];
ll fac[N][2],ans=1;
const ll P=1e9+7;
ll qpw(ll a,ll b){
	ll res=1;
	while(b){
		if(b&1) (res*=a)%=P;
		(a*=a)%=P;
		b>>=1;
	}
	return res;
}
ll C(ll n,ll m){
	return fac[n][0]*fac[n-m][1]%P*fac[m][1]%P;
}
void dfs(int u){
	vis[u]=1;
	cnta++;
	if(c[u]^color[u]) cnt1++;
	for(int v:e[u]){
		if(vis[v]&&color[v]!=color[u]^1) flag=0;
		else color[v]=color[u]^1;
		if(!vis[v]) dfs(v);
	}
}
int main(){
	fac[0][0]=1;
	for(int i=1;i<N;i++) fac[i][0]=fac[i-1][0]*i%P;
	fac[N-1][1]=qpw(fac[N-1][0],P-2);
	for(int i=N-1;i>=1;i--) fac[i-1][1]=fac[i][1]*i%P;
	scanf("%d%d",&n,&m);
	for(int i=1;i<=n;i++) scanf("%d",&c[i]);
	while(m--){
		scanf("%d%d",&a,&b);
		e[a].push_back(b);
		e[b].push_back(a);
	}
	for(int i=1;i<=n;i++)
		if(!vis[i]){
			flag=1,cnt1=cnta=0;
			dfs(i);
			if(flag) (ans*=C(cnta,cnt1))%=P;
			else (ans*=qpw(2,cnta-1))%=P;
		}
	printf("%lld",ans);
}
```
