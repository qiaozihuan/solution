依旧不会计数。写篇题解记录一下。

### 题意

给定一棵以 $1$ 为根的树，对于每个 $i \in [1,n]$ 求拓扑序 $p_i=i$ 的方案数。

### 思路

令 $sub(x)$ 为 $x$ 的子树（不包含 $x$），$siz_x$ 为 $x$ 的子树大小（包含 $x$）。

首先有一个前置知识是一棵有根树的拓扑序数量为 $\displaystyle \frac{(n-1)!}{\prod_{i \in sub(root)} siz_i}$，等价于去除了根的拓扑序数量，具体推导可以通过 dp，这里不再赘述。

对于 $x$，$sub(x)$ 内的点一定在 $x$ 后面，因此可以先求出不考虑 $sub(x)$ 的方案数，再通过简单计算得到。

于是可以设 $dp_{x,i}$ 表示不考虑 $sub(x)$ 时，$p_x=i$ 的方案数。边界有 $dp_{1,1}=1$。

现在把 $x$ 向 $y$ 转移，考虑 $dp_{x,i}$ 如何转移到 $dp_{y,j}(j>i)$。即在新的拓扑序中从 $x$ 后面除了第 $j$ 位的 $n-siz_y-i$ 个位置中选择 $siz_x-siz_y-1$ 个位置放新加入的点，剩余位置放原本的点，最后在第 $j$ 个位置放入 $y$。放入新加入的点的方案数就是 $\set x \cup sub(x) \setminus sub(y)$ 这棵子树去掉 $x$ 的拓扑序方案数，可以通过上面的公式得到。

则有

$$\displaystyle
dp_{y,j}=\sum_{i=1}^{j-1} dp_{x,i} \times \binom{n-siz_y-i}{siz_x-siz_y-1} \times \frac{(siz_x-siz_y-1)!}{\prod_{p \in sub(x) \setminus sub(y)} siz_p}
$$

拓扑序分母的计算可以预处理子树内所有点的 $\prod siz$ 得到。后面的和式只和 $i$ 有关，做前缀和即可做到 $O(n)$ 转移。

现在要通过 $dp_{x,x}$ 求解答案，考虑把 $sub(x)$ 的点也加入拓扑序，和转移类似，即从 $n-x$ 个位置中选择 $siz_x-1$ 个位置放 $sub(x)$ 中的点，其他位置放原本的点。

则点 $x$ 的答案为

$$
dp_{x,x} \times \binom{n-x}{siz_x-1} \times \frac{(siz_x-1)!}{\prod_{p \in sub(x)} siz_p}
$$

时间复杂度 $O(n^2)$。

:::success[code]
```cpp
#include<bits/stdc++.h>
using namespace std;

const int N=5005,mod=998244353;

int n;
vector<int> son[N];
int siz[N],sizp[N],inv[N];
int fac[N],invFac[N];
int dp[N][N];

inline int qpow(int a,int b){
	int res=1;
	while(b){
		if(b&1)res=1ll*a*res%mod;
		a=1ll*a*a%mod;
		b>>=1;
	}
	return res;
}

inline int C(int n,int m){
	if(n<0||m<0||m>n)return 0;
	return 1ll*fac[n]*invFac[m]%mod*invFac[n-m]%mod;
}

inline void dfs(int x){
	siz[x]=sizp[x]=1;
	for(auto y:son[x]){
		dfs(y);
		siz[x]+=siz[y];
		sizp[x]=1ll*sizp[x]*sizp[y]%mod;
	}
	sizp[x]=1ll*sizp[x]*siz[x]%mod;
	inv[x]=qpow(sizp[x],mod-2);
}

inline void DP(int x){
	for(auto y:son[x]){
		int num=1ll*fac[siz[x]-siz[y]-1]*inv[x]%mod*siz[x]%mod*sizp[y]%mod;
		for(int i=1;i<=n-1;i++)
			dp[y][i+1]=1ll*dp[x][i]*C(n-siz[y]-i,siz[x]-siz[y]-1)%mod*num%mod;
		for(int i=2;i<=n;i++)
			(dp[y][i]+=dp[y][i-1])%=mod;
		DP(y);
	}
}

int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	cin>>n;
	fac[0]=invFac[0]=fac[1]=invFac[1]=1;
	for(int i=2;i<=n;i++){
		int fa;
		cin>>fa;
		son[fa].push_back(i);
		fac[i]=1ll*fac[i-1]*i%mod;
		invFac[i]=qpow(fac[i],mod-2);
	}
	dp[1][1]=1;
	dfs(1);
	DP(1);
	for(int i=1;i<=n;i++)
		cout<<1ll*dp[i][i]*C(n-i,siz[i]-1)%mod*fac[siz[i]]%mod*inv[i]%mod<<' ';
	return 0;
}
```
:::
