# Solution

AH 貌似没有参加这次省选联考。下文中我把 $S=\{x|a \le x \le b,x \in \mathbb{Z}\}$ 简写为 $[a,b]$。

首先，考虑钦定最大值为 $v$，那我们只能填 $[v-k,v]$ 这一段区间内的数。但是你发现，如果实际之差为 $t \le k$，它会被计算 $k-t+1$ 次。然而 $1=(k-t+1)-(k-1-t+1)$，因此我们可以把 $k$ 和 $k-1$ 分别做一遍之后作差。所以不妨使用**树形 DP**，很容易做到 $O(nK)$，可以获得 $30$ 分（怎么这么少）。

考虑如果只有一个节点怎么做。实际上我们只需要分类讨论 $[l,r]$ 和 $[v-k,v]$ 的关系。不难发现，当 $k$ 确定的时候，$|[l,r] \cap [v-k,v]|$ 是关于 $v$ 的**分段一次函数**，而 $\sum_{x \in [l,r] \cap [v-k,v]} x$ 是关于 $v$ 的**分段二次函数**，且断点恰好是 $[l,r]$ 和 $[v-k,v]$ 的相对位置关系发生改变（相对位置关系包括相交，包含。本质上就是四个端点之间相对大小关系）处，最多有 $4$ 个端点。于是考虑把整个 $[0,10^9]$ 按这些端点分成最多 $4n$ 个区间，每个区间内每个节点上都是简单的一次函数和二次函数。

那么很容易想到，找出一条长度为 $l$ 的链，在单个的区间内，方案总数是一个关于 $v$ 的 $l$ 次多项式，权值和是关于 $v$ 的 $l+1$ 次多项式。那么整棵树的答案是所有链的答案的和，次数不变。$v$ 求和（从这个区间的下界求到上界），是一个关于上界的 $n+2$ 次多项式（两问都是，或者更少。）这启发我们可以拉格朗日插值。

所以现在问题直接转化为：给你 $v$，求这个状态下的两问的答案。化归为我们最开始的 $30$ 分做法。

这样复杂度就是 $O(n^3)$（你要预处理逆元，防止被卡常）。

代码：

```cpp
#include<bits/stdc++.h>
#define int long long
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=200+10,MOD=1e9+7;
int n,k,l[MAXN],r[MAXN],dp1[MAXN],dp2[MAXN],inv[MAXN],ans1,ans2,tot,lsh[MAXN*5];
int L[MAXN],R[MAXN],len[MAXN];
int cnt,x1[MAXN],y1145[MAXN],x2[MAXN],y2[MAXN],sum[MAXN];
vector<int> G[MAXN];
int qpow(int base,int p) {
	int ans=1;
	while(p) {
		if(p&1) ans=ans*base%MOD;
		base=base*base%MOD,p>>=1;	
	}
	return ans;
}
void dfs1(int u,int f) {
	ans1=(ans1+len[u])%MOD,dp1[u]=len[u];
	for(auto v:G[u]) {
		if(v==f) continue;
		dfs1(v,u);
		ans1=(ans1+sum[u]*dp1[v]%MOD*len[u])%MOD;
		ans1=(ans1+dp1[v]*len[u])%MOD;
		dp1[u]=(dp1[u]+len[u]*dp1[v])%MOD;
		sum[u]=(sum[u]+dp1[v])%MOD;
	}
	return ;
}
void dfs2(int u,int f) {
	if(len[u]) {
		int v=((L[u]+R[u])*len[u]/2)%MOD,cnt=1,sum=1;
		for(auto v:G[u]) {
			if(v==f) cnt=(cnt+dp2[u]*sum)%MOD,sum=(sum+dp2[u])%MOD;
			else cnt=(cnt+dp1[v]*sum)%MOD,sum=(sum+dp1[v])%MOD;
		}
		ans2=(ans2+v*cnt)%MOD;
	}
	for(auto v:G[u]) if(v!=f) dp2[v]=(1+dp2[u]+sum[u]-dp1[v])*len[u]%MOD;
	for(auto v:G[u]) if(v!=f) dfs2(v,u);
	return ;
}
pair<int,int> calc(int k,int v) {
	memset(sum,0,sizeof(sum)),memset(dp1,0,sizeof(dp1)),memset(dp2,0,sizeof(dp2));	
	ans1=ans2=0;
	ffor(i,1,n) L[i]=max(l[i],v-k),R[i]=min(r[i],v),len[i]=max(0ll,R[i]-L[i]+1);
	dfs1(1,0),dfs2(1,0);
	return {ans1,ans2};
}
pair<int,int> lagrange(int pos) {
	int ans1=0,ans2=0;
	ffor(i,1,cnt) {
		int mul1=y1145[i],mul2=y2[i];
		ffor(j,1,cnt) if(i!=j) {
			if(i>j) mul1=mul1*(pos-x1[j])%MOD*inv[i-j]%MOD,mul2=mul2*(pos-x2[j])%MOD*inv[i-j]%MOD;
			else mul1=mul1*(-pos+x1[j])%MOD*inv[j-i]%MOD,mul2=mul2*(-pos+x2[j])%MOD*inv[j-i]%MOD;
		}
		ans1=(ans1+mul1)%MOD,ans2=(ans2+mul2)%MOD;
	}
	return {ans1,ans2};
}
pair<int,int> solve(int k) {
	tot=0; int ans1=0,ans2=0;
	ffor(i,1,n) lsh[++tot]=r[i]+1,lsh[++tot]=r[i]+k+1,lsh[++tot]=l[i],lsh[++tot]=l[i]+k+1;
	sort(lsh+1,lsh+tot+1),tot=unique(lsh+1,lsh+tot+1)-lsh-1;
	ffor(i,1,tot-1) {
		cnt=0; int pre1=0,pre2=0;
		ffor(j,lsh[i],min(lsh[i+1]-1,lsh[i]+n+1)) {
			auto pr=calc(k,j);
			x1[++cnt]=j,pre1=(pre1+pr.first)%MOD,y1145[cnt]=pre1;
			x2[cnt]=j,pre2=(pre2+pr.second)%MOD,y2[cnt]=pre2;
		}
		auto pr=lagrange(lsh[i+1]-1);
		ans1=(ans1+pr.first)%MOD,ans2=(ans2+pr.second)%MOD;
	}
	return {ans1,ans2};
}
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>k;
	ffor(i,1,n+1) inv[i]=qpow(i,MOD-2);
	ffor(i,1,n) cin>>l[i]>>r[i];
	ffor(i,1,n-1) {
		int u,v; cin>>u>>v;
		G[u].push_back(v),G[v].push_back(u);	
	}
	auto pr1=solve(k),pr2=solve(k-1);
	cout<<((pr1.first-pr2.first)%MOD+MOD)%MOD<<'\n';
	cout<<((pr1.second-pr2.second)%MOD+MOD)%MOD<<'\n';
	return 0;
}
```
