很考察洞察力的一道题。

先考虑弱化版的问题：如果所有的 $m_i$ 都等于 $2^k-1$，我们发现除了 $k$ 最大的那个数，其他都可以随便选，而最大的那个数只剩一种选择使得异或和为 $0$。

为什么可以这样选呢？因为如果先选大的数，小的数可能不会存在构造方案使得异或和为 $0$。这样再算是难以统计的。

然后考虑原问题。如果 $x≤m_i$，$x$ 的最高几位（可能 $0$ 位）一定与 $m_i$ 相同，分界处的那一位 $x$ 是 $0$，$m_i$ 是 $1$。之后的几位 $x$ 可以随便选。

受到弱化版解法的启发，我们找到的关键的一点：如果某一个 $a_i$ 后几位可以随便选了，那就不用管后面怎么选，利用 $a_i$ 平衡，使得异或和为 $0$ 即可。

于是我们可以枚举所有 $a_i$ 的最高分界位，这一位之前的 $a_i$ 与 $m_i$ 的二进制位完全相同。为了统计答案，需要确定以下两点：

- 后面可以随便选的 $a_i$ 的方案总数。
- 用于平衡的 $a_i$ 的方案总数。

前者直接将这一位不是 $1$ 的 $a_i$ 的贡献乘起来即可。

后者令 $dp_{i,k}$ 为枚举到第 $i$ 个，用 $j$ 个数去平衡的方案数，转移是平凡的。

```cpp
#include<bits/stdc++.h>
#define ll unsigned long long
using namespace std;
const int N=64;
ll n,m,a[N],sum,cnt,idx,ans,dp[N][N],f[N];
vector<ll> v[N];
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n;
	for(int j=0;j<32;j++) f[j]=1;
	for(int i=1;i<=n;i++){
		cin>>a[i],sum|=a[i],cnt^=a[i];
		for(int j=31;j>=0;j--){
			if(a[i]>>j&1) a[i]-=(1ll<<j),v[j].push_back(a[i]);
			else f[j]*=a[i]+1;
		}
	}
	sort(a+1,a+n+1);
	for(int i=31;i>=0;i--){
		m=v[i].size();
		dp[0][0]=1;
		for(int j=0;j<v[i].size();j++){
			for(int k=0;k<m;k++){
				dp[j+1][k+1]=dp[j][k]*(v[i][j]+1)+
				dp[j][k+1];
			}
			dp[j+1][0]=dp[j][0];
		}
		for(int j=0;j<m;j+=2){
			ans+=(1ull<<i*(m-j-1))*dp[m][j]*f[i];
		}
		if(m&1) break;
		else if(!i) ans+=!cnt;
	}
	cout<<ans-1;
	return 0;
}
```
