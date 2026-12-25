# 题意
求一个长为 $N$ 字符串 $S$，仅有小写字母组成，满足以下条件的可能个数：
- 令 $T_i$ $(1\le i\le N)$ 为 $S$ 删去第 $i$ 个字符并将前后字符相接所得的字符串。对于每个 $j$ $(1\le j\le M)$ 满足 $T_{A_j} \le T_{B_j}$。

其中 $T_{A_j} \le T_{B_j}$ 表示 $T_{A_j}$ 等于 $T_{B_j}$ 或 $T_{A_j}$ 在字典序上小于 $T_{B_j}$。

~原题实在是精简，只稍微改了下，不是我懒哈~

# 解法
我们发现 $A_i$ 和 $B_i$ 的大小关系会使这段区间需满足两种不同的关系~废话~：
* 当 $A_i \leq B_i$ 时，对于 $A_i \leq i < B_i$ 满足 $S_i \leq S_{i+1}$，我们称它为一类。
* 当 $A_i \geq B_i$ 时，对于 $B_i \leq i < A_i$ 满足 $S_i \geq S_{i+1}$，我们称它为二类。

我们考虑 **DP**，设 $dp_{i,j}$ 为 $S_i$ 为 $j$ 时 $S_{1 \sim n}$ 合法字符串的方案数。

当 $S_i=S_{i+1}$ 时，肯定是合法的，直接转移:
$dp_{i+1,j} \gets dp_{i,j}$。
那当 $S_i$

那当 $S_i \neq S_{i+1}$ 时怎么办呢？

当 $S_i < S_{i+1}$ 时，说明有一段字符（都为 $S_i$）都一样的连续段结束了，我们枚举这个连续段的开始位置，设它为 $k$，由于 $S_i<S_{i+1}$，那么就不应该存在左端点在区间 $[k,i]$，右端点在 $[i+1,n]$ 的二类约束条件区间，否则这个 $k$ 就是非法的。

这其实是在求满足左端点在 $[1,i]$，右端点在 $[i+1,n]$ 的二类约束区间中，左端点最右的区间的左端点的位置 $p$，那么所有合法的 $k$ 就属于区间 $[p+1,i]$ 中，发现这个是连续的，这个东西的维护可以用 set ~（不会的见代码）~，其实也可用并查集，~但主播不想打~。

接着考虑状态的转移，因为 $S_i<S_{i+1}$，所以我们设 $S_{i+1}$ 为 $x$，$S_{i}$ 为 $y$，那么转移为:
$$
\large 
dp_{i+1,x} \gets \sum_{k=p+1}^{i} dp_{k,y}-dp_{k-1,y}
$$
因为展开时中间的那些状态会消掉，所以可以化简为:
$$
\large
dp_{i+1,x} \gets dp_{i,y}-dp_{p,y}
$$

直接维护一次需 $O(|\sum|^2)$，后缀和维护可得 $O(|sum|)$ 的时间复杂度（$|\sum|$ 为小写字母个数，即 $26$）。

当 $S_i > S_{i+1}$ 时，同理（非常类似），维护时用前缀和即可，此处略。

# 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N=5e5+100,M=30,mod=1e9+7;
int n,m;
ll ans;
ll pre[M],suf[M],dp[N][M];
vector<ll> add[N][2],del[N][2];
void f(ll &x,ll y){
	x+=y;
	if(x>=mod) x%=mod;
}
int main(){
	cin>>n>>m;
	for(int i=1;i<=m;i++){
		int l,r,id=0; cin>>l>>r;
		if(l>r)
			id=1,swap(l,r);
		add[l][id].push_back(l);
		del[r][id].push_back(l);
	}
	for(int i=1;i<=26;i++) dp[1][i]=1;
	multiset<int> st[2];
	st[0].insert(0); st[1].insert(0);
	for(int i=1;i<n;i++){
		for(int s=0;s<2;s++)
			for(int it:add[i][s])
				st[s].insert(it);
		for(int s=0;s<2;s++)
			for(int it:del[i][s]){
				auto jt=st[s].lower_bound(it);
				st[s].erase(jt);
			}
        int s0=*st[0].rbegin(),s1=*st[1].rbegin();
		for(int j=1;j<=26;j++){
			dp[i+1][j]=dp[i][j]; //Si==Si+1
			pre[j]=(dp[i][j]-dp[s0][j]+mod)%mod; //Si!=Si+1 Si<Si+1 二类 x>j
			suf[j]=(dp[i][j]-dp[s1][j]+mod)%mod; //Si!=Si+1 Si>Si+1 一类 x<j
		}
		for(int j=1;j<=26;j++) f(pre[j],pre[j-1]);
		for(int j=26;j>=1;j--) f(suf[j],suf[j+1]);
		for(int j=1;j<=26;j++)
			f(dp[i+1][j],pre[j-1]+suf[j+1]);
	}
	for(int i=1;i<=26;i++)
		f(ans,dp[n][i]);
	cout<<ans<<"\n";
	return 0;
}
```
