# [题目传送门](https://www.luogu.com.cn/problem/P7143)

# 思路：

1. 计算点的贡献：

    考虑一个区间对应的节点个数，就是把这个区间扔到线段树上时，节点裂开的次数 $+1$（显然一次裂开会增加一个点，$+1$ 是因为最初有一个点）。

    所以我们考虑计算每个点裂开的方案数，这就等价于求有多少个区间跨越这个节点的中点且不完全包含这个节点。

2. 动态规划:

    假设一个节点在原序列中对应区间的左边有 $l$ 个位置，右边有 $r$ 个位置，并设这个点两个儿子对应区间大小分别为 $ls$ 和 $rs$。

    那么能使得这个点裂开的区间可以分成三类：被这个点包含、完全包含左儿子、完全包含右儿子。

    总计算式就应该是 $(ls\times rs-1)+l\times (rs-1)+r\times (ls-1)$。

    现在我们想 dp 这玩意，$ls$ 和 $rs$ 是可以根据当前节点对应区间大小 $n$ 直接计算的，且由于这是一棵标准线段树，可能的区间大小只有 $O(\log n)$ 种，可以计入状态。但如果我们把 $l$ 和 $r$ 一同维护进状态里显然爆炸。

    但根据我们之前总计算式的形式，发现一个点的贡献可以表示为 $a+l\times b+r\times c$。

    所以我们设 $F_n,L_n,R_n$ 表示一个大小为 $n$ 的节点整棵子树的贡献为 $F_n+l\times L_n+r\times R_n$。

    从左子节点向上转移的贡献为 $F_{ls}+l\times L_{ls}+(r+rs)\times R_{ls}$，即 $(F_{ls}+rs\times R_{ls})+l\times L_{ls}+r\times R_{ls}$，依然可以保持这个形式不变，右子节点向上转移同理。

代码如下：
```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int N=1e6+10;
const int INF=0x3f3f3f3f;
const int mod=1000000007;
int T,n;
map<int,int> F,L,R;
void solve(const int& n){
	if(F.count(n)){
		return;
	}
	int ls=n+1>>1,rs=n-ls;
	Solve(ls);
	Solve(rs);
	F[n]=(F[ls]+F[rs]+rs%mod*R[ls]+ls%mod*L[rs]+(ls%mod)*(rs%mod)-1)%mod;
	L[n]=(L[ls]+L[rs]+rs-1)%mod;
	R[n]=(R[ls]+R[rs]+ls-1)%mod;
}
signed main(){
	cin>>T;
	F[1]=L[1]=R[1]=0;
	while(T--){
		cin>>n;
		solve(n);
		cout<<(F[n]+(n%mod)*(n%mod+1)/2)%mod<<endl;
	}
	return 0;
}
```
