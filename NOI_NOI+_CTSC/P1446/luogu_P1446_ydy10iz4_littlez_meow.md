小清新群论题！

[题目指路](https://www.luogu.com.cn/problem/P1446)。

## step 1：群论建模

群论题最重要的是建模。

看到洗牌法很像置换，想到群论，考虑是用 Pólya 定理还是 Burnside 引理。

由于其中的染色是有规定数量的，不是任意染色，并不好用 Pólya 定理，因此考虑 Burnside 引理。

首先是等价类个数 $|X/G|$，这是要求的答案个数。

然后是置换群 $G$。

我们先看题面里说的：“输入数据保证任意多次洗牌都可用这 $m$ 种洗牌法中的一种代替，且对每种洗牌法，都存在一种洗牌法使得能回到原状态。”前半句的意思是满足封闭性，后半句的意思是存在逆元。

洗牌法构成置换群吗？不构成。

回想群的定义，逆元有封闭性有，置换乘法本身满足结合律，但是，没有单位元，即恒等置换。

因此，群 $G$ 应由洗牌法和恒等置换，加上置换乘法组成。

仔细想想你会发现，加上恒等置换并不影响答案，因为恒等置换是说明自己和自己同属一个等价类。

所以得到 $|G|=m+1$。

最后对于置换 $g$ 不动点个数 $|X^g|$，就是染色后进行置换染色不变的方案数。

## step 2：计算不动点

接下来就对于每个置换的不动点个数。

简单分析可以发现，如果 $i$ 置换到 $p_i$，那么原图中 $i$ 和 $p_i$ 一定是一种颜色。

由此推知，将一个置换拆成若干循环置换，这些循环置换对应的位置都只能有一种颜色。

设一共有 $t$ 个循环置换，第 $i$ 个循环置换的长度是 $l_i$，这个问题就转化为：计算把 $l$ 划分成三个集合，使三个集合中元素的和分别为 $S_r,S_b,S_g$ 的方案数。

这是什么？背包问题！

设 $dp_g(x,i,j,k)$ 表示对于置换 $g$，考虑到第 $x$ 个循环置换，三个集合里的和分别为 $i,j,k$ 的方案数。（下面省略 $dp$ 的下标）

边界条件：$dp(0,0,0,0)=1$，即什么都不放一种。

状态转移方程是下面几条：

1. 如果 $i>l_x,dp(x-1,i-l_x,j,k)\to dp(x,i,j,k)$

2. 如果 $j>l_x,dp(x-1,i,j-l_x,k)\to dp(x,i,j,k)$

3. 如果 $k>l_x,dp(x-1,i,j,k-l_x)\to dp(x,i,j,k)$

不动点个数为 $dp(t,S_r,S_b,S_g)$。

第一位可以滚动数组滚掉，空间复杂度 $O(S_rS_bS_g)$。

最后带入 Burnside 引理公式

$$|X/G|=\dfrac 1 {|G|}\sum\limits_{g\in G}|X^g|$$

即答案为
$$\dfrac 1 {m+1}\sum\limits_{g\in G}dp_g(t,S_r,S_b,S_g)$$

时间复杂度 $O(mnS_rS_bS_g)$，这么小的数据肯定能过。

## step 3：附上代码

```cpp
#include<bits/stdc++.h>
#define F(i,a,b) for(int i(a),i##i(b);i<=i##i;++i)
#define R(i,a,b) for(int i(a),i##i(b);i>=i##i;--i) 
#define ll long long
using namespace std;
int sr,sb,sg,m,n,p,X[61][61];
int cycle[61],cnt;
inline ll qpow(ll base,int expo){
	ll res(1);
	while(expo){
		if(expo&1) res=res*base%p;
		base=base*base%p;
		expo>>=1;
	}
	return res;
}
inline void calc_cycle(int num){
	memset(cycle,0,sizeof(cycle));
	cnt=0;
	bool book[61]={};
	F(i,1,n){
		if(book[i]) continue;
		int now(i);
		++cnt;
		while(!book[now]) book[now]=1,now=X[num][now],++cycle[cnt];
	}
	return;
}
int ans,dp[2][21][21][21];
inline void dp_stable(){
	memset(dp,0,sizeof(dp));
	dp[0][0][0][0]=1;
	F(t,1,cnt){
		int now=t&1,last=now^1;
		memset(dp[now],0,sizeof(dp[now]));
		F(i,0,sr) F(j,0,sb) F(k,0,sg){
			if(i-cycle[t]>=0) dp[now][i][j][k]+=dp[last][i-cycle[t]][j][k];
			if(j-cycle[t]>=0) dp[now][i][j][k]+=dp[last][i][j-cycle[t]][k];
			if(k-cycle[t]>=0) dp[now][i][j][k]+=dp[last][i][j][k-cycle[t]];
			dp[now][i][j][k]%=p;
		}
	}
	return;
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>sr>>sb>>sg>>m>>p;
	n=sr+sb+sg;
	F(i,1,m) F(j,1,n) cin>>X[i][j];
	F(i,1,n) X[0][i]=i;
	F(i,0,m){
		calc_cycle(i);
		dp_stable();
		ans+=dp[cnt&1][sr][sb][sg];
		ans>=p&&(ans-=p);
	}
	cout<<qpow(m+1,p-2)*ans%p;
	return 0;
} 
```

完结撒花 qwq~
