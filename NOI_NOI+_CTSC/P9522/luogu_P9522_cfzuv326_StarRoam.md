[P9522 [JOIST 2022] 错误拼写 / Misspelling](https://www.luogu.com.cn/problem/P9522)

感觉题解区里的题解写的都有一点乱。

首先，题意可以转化为当有 $A < B$ 时，对于区间 $[A,B-1]$ 我们要找到第一个满足 $s_i > s_{i+1}$ 并且前面都满足 $s_i=s_{i+1}$，或者是此区间 $s_i$ 全都相等。而对于 $A > B$ 也是同理。

于是我们设 $f_{i,j}$ 为枚举到第 $i$ 位时，且第 $i$ 位是 $j$ 的合法方案数。

- 假设 $s_i=s_{i+1}$，有 $f_{i,j} \rightarrow f_{i+1,j}$

- 假设 $s_i > s_{i+1}$， 于是我们可以枚举一个 $k$，是在 $i+1$ 之前最后一个满足 $s_{k} \ne s_{k-1}$ 的位置，则对于 $k \le L \le i$ 且 $i+1 \le R$ 都必须为第一类约束条件，其中 $L$、$R$ 为所被约束区间的左右端点，已发现 $k$ 所满足的一定是一段连续区间，即 $k \in [p,i]$，其中 $p$ 大于目前 $R \ge i+1$ 的所有第二类约束条件的最右边的左端点。

  有：

  $$f_{i,x}=\sum_{j=x+1}^{26} \sum_{k=p}^{i} (f_{k,j}-f_{k-1,j})$$

  化简，得：

  $$f_{i,x}=\sum_{j=x+1}^{26} (f_{i,j}-f_{p-1,j})$$

  可以使用前缀和优化。

- 对于 $s_i < s_{i+1}$ 同理。

对于求解 $p$ 我们可以考虑使用 multiset 维护动态删点以及求最值。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
const int N=5e5+5;
const int MOD=1e9+7;
int n,m;
int ct1[N],ct2[N];
vector<int> del1[N],del2[N];
multiset<int> s1,s2;
ll f[N][30],g[30];
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n>>m;
	for(int i=1;i<=m;i++)
	{
		int a,b;
		cin>>a>>b;
		if(a<b){
			ct1[a]++;
			del1[b].push_back(a);
		}
		else{
			ct2[b]++;
			del2[a].push_back(b);
		}
	}
	s1.insert(0);
	s2.insert(0);
	for(int i=1;i<=26;i++) f[1][i]=1;
	for(int i=1;i<n;i++)
	{
		for(int j=1;j<=ct1[i];j++) s1.insert(i);
		for(int j=1;j<=ct2[i];j++) s2.insert(i);
		auto it=s2.end();
		it--;
		int p=(*it)+1;
		for(int j=1;j<=26;j++)
			g[j]=(f[i][j]-f[p-1][j]+MOD)%MOD;
		ll sum=0;
		for(int j=26;j>=1;j--)
		{
			f[i+1][j]=(f[i+1][j]+sum)%MOD;
			sum=(sum+g[j])%MOD;
		}
		sum=0;
		it=s1.end();
		it--;
		p=(*it)+1;
		for(int j=1;j<=26;j++)
			g[j]=(f[i][j]-f[p-1][j]+MOD)%MOD;
		for(int j=1;j<=26;j++)
		{
			f[i+1][j]=(f[i+1][j]+sum)%MOD;
			sum=(sum+g[j])%MOD;
		}
		for(int j=1;j<=26;j++)
			f[i+1][j]=(f[i+1][j]+f[i][j])%MOD;
		for(auto v:del1[i+1])
			s1.erase(s1.find(v));
		for(auto v:del2[i+1])
			s2.erase(s2.find(v));
	}
	ll ans=0;
	for(int i=1;i<=26;i++)
		ans=(ans+f[n][i])%MOD;
	cout<<ans;
	return 0;
}
```
