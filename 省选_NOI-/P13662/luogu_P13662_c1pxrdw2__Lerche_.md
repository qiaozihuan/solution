驻波驻波，$\text{mex}$ 定义还是太吃操作了，有没有又唐又屎山的做法。

有的有的！！

# 思路分析

首先，若 $a_i\ne a_{i-1}$ 或 $b_i\ne b_{i+1}$，那么可以确定排列 $q_i$ 的第 $i$ 个位置是什么。

但还是有点无从下手，先考虑弱化的问题：整个排列已经明确。

根据表层定义，若区间 $[l,r]$ 的 $\text{mex}$ 为 $k$，则需要满足：

- $0\sim k-1$ 都在区间中出现。

- $k$ 不在区间中出现。


维护两个变量 $L,R$。若 $k$ 出现在排列的 $p_k$ 这个位置，且当 $l\in [1,L],r\in [R,n]$ 时区间 $[l,r]$ 的 $\text{mex}$ 为 $k-1$，分情况讨论：

1. $p_k<L$，则当 $l\in (p_k,L]  ,r\in [R,n]$ 时区间满足条件。

2. $p_k>R$，则当 $l\in [1,L],r\in [R,p_k)$ 时区间满足条件。

计算合法区间数量后更新 $L,R$ 值即可完成。

回到原问题，若排列不明确怎么办？不妨仍然沿用上面的做法。若 $k$ 的位置已知，则计算方式不变，若未知，继续分析。

不难发现一个结论：若 $k$ 的位置位置，**则 $p_{k}\in [L,R]$ 一定满足**。若不满足，则 $k$ 应当出现在前缀最大值位置或后缀最大值位置，与 $k$ 位置未知矛盾。

因此。若当 $l\in [1,L],r\in [R,n]$ 且 $[l,r]$ 的 $\text{mex}\ge k$，若 $k+1$ 未知，则 $\text{mex}\ge k+1$，若 $k+2$ 未知，可以继续推出 $\text{mex}\ge k+2$。令 $nxt_k$ 表示 $> k$ 的数中最小的确定位置的数，则当 $1\in [1,L],r\in [R,n]$ 时，区间 $[l,r]$ 的 $\text{mex}$ 为 $nxt_k$。

不难发现虽然排列不唯一，当排列的权值是唯一确定，延续上面的做法可以 $O(n)$ 的时间复杂度内算出这个权值。接下来问题在于算出排列。

不难发现对于排列上一个位置，他的值都必须满足大于 $\max(a_i,b_i)$。将所有**未确定的值的位置**找出，并将所有**未确定位置的值**按照从小到大的顺序填入；假设当前要填入 $r$，有 $m$ 个位置 $\max(a_i,b_i)\le r$，再次之前已经填入了 $p$ 个数，则 $r$ 有 $m-p$ 种选择填入，根据乘法原理全部乘起来即可。

为什么要从小到大枚举？若 $a<b$，则 $a$ 可以填入的位置 $b$ 也一定可以填入，若先填 $b$ 再填 $a$，可能会导致 $a$ 没有地方可填，从而计算出错误的方案数。

计算 $m$ 可以用排序后二分查找或简单扫一遍，时间复杂度均为 $O(Tn\log n)$。

::::info[代码]
```cpp
#include <iostream>
#include <cstdio>
#include <vector>
#include <algorithm>
#define int long long
using namespace std;
const int N=2e5+10;
const int mod=998244353;
int n,a[N],b[N],pos[N];
int v[N],m,nxt[N],mk[N];
long long L,R,ans;
void clear(){
	L=R=ans=0;
	for(int i=1;i<=n;i++)a[i]=b[i]=mk[i]=0;
	for(int i=0;i<=n;i++)pos[i]=v[i]=nxt[i]=0;
	n=m=0;return;
}
int work(){
	scanf("%lld",&n);
	for(int i=1;i<=n;i++)scanf("%lld",a+i);
	for(int i=1;i<=n;i++)scanf("%lld",b+i);
	a[0]=-1,b[n+1]=-1;
	for(int i=1;i<=n;i++)if(a[i]!=a[i-1])pos[a[i]]=i,mk[i]=1;
	for(int i=n;i>=1;i--)if(b[i]!=b[i+1])pos[b[i]]=i,mk[i]=1;
	for(int i=n-1,x=0;i>=0;i--){
		if(pos[i]){
			nxt[i]=x;
			x=i;
		}
	}
	L=n,R=1;
	for(int i=0;;i=nxt[i]){
		L=min(L,1ll*pos[i]),R=max(R,1ll*pos[i]);
		long long v=nxt[i];
		if(!v)break;	
		if(pos[v]<L){
			ans+=(L-pos[v])*(n-R+1)%mod*v%mod;
			ans%=mod;
		}else{
			ans+=L*(pos[v]-R)%mod*v%mod;
			ans%=mod;
		}
	}
	ans+=n;ans%=mod;
	for(int i=1;i<=n;i++){
		if(!mk[i])v[++m]=max(a[i],b[i]);
	}
	sort(v+1,v+1+m);
	for(int i=0,c=0;i<n;i++){
		if(pos[i])continue;
		int x=lower_bound(v+1,v+1+m,i)-v-1;
		ans*=(x-c),c++,ans%=mod;
	}
	printf("%lld\n",ans);
	return 0;
} 
signed main(){
	int T;
	scanf("%lld",&T);
	while(T--)work(),clear();
	return 0;
}
```

::::

如有错误，请指出。
