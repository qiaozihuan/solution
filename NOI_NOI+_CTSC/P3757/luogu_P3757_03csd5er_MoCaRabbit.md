一道比较简单的题，感觉没有紫。

键盘的限制是个树形结构。

考虑一个子树已经知道子树内的排名关系，合并两个子树的时候两个子树之间的排布顺序没有限制。

我们直接设 $dp_{i,j}$ 为 $i$ 在 $i$ 的子树里的排名为 $j$ 的方案数。

然后每次可以枚举根的排名，比根排名小的在左边的个数，左边儿子的排名，右边儿子的排名进行转移。

你就出现了一个 $O(n^5)$ 的算法。

发现枚举左边儿子的排名，右边儿子的排名的计算是 $\sum_{x\in X}\sum_{y\in Y}xy$ 形式的东西，直接变成 $(\sum_{x\in X}x)(\sum_{y\in Y}y)$，那就可以 $O(n^4)$ 计算了。

又发现 $\sum_{x\in X}x$ 和 $\sum_{y\in Y}y$ 是两个前缀和形式的东西，直接上前缀和优化。

那就是 $O(n^3)$ 的了。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int mod=1000000007;
int n,dp[110][110],S[110][110],siz[110],c[110][110];
string s;
signed main() {
	cin>>n>>s,s="  "+s;
	for(int i=0;i<=n;i++) c[i][0]=1;
	for(int i=1;i<=n;i++) for(int j=1;j<=n;j++) c[i][j]=(c[i-1][j-1]+c[i-1][j])%mod;
	for(int i=n;i>=1;i--){
		int u=2*i,v=2*i+1;
		siz[i]=1;
		if(u<=n && v<=n){
			siz[i]+=siz[u]+siz[v];
			for(int j=1;j<=siz[i];j++){
				for(int k=0;k<=siz[u];k++){//枚举在左边出现了多少个 
					int t=siz[u]-k;
					int K=j-1-k,T=siz[v]-K;
					if(K<0 || T<0) continue;
					if(s[u]=='>' && !k) continue;
					if(s[u]=='<' && !t) continue;
					if(s[v]=='>' && !K) continue;
					if(s[v]=='<' && !T) continue;
					dp[i][j]=(dp[i][j]+c[j-1][k]*c[siz[i]-j][t]%mod*(s[u]=='>' ? S[u][k] : S[u][siz[u]]-S[u][k]+mod)%mod*(s[v]=='>' ? S[v][K] : S[v][siz[v]]-S[v][K]+mod)%mod)%mod;
				}
			}
		}
		else if(u<=n){
			siz[i]+=siz[u];
			for(int j=1;j<=siz[i];j++){
				if(s[u]=='<')
					for(int k=j+1;k<=siz[i];k++) dp[i][j]=(dp[i][j]+dp[u][k-1])%mod;
				else for(int k=1;k<j;k++) dp[i][j]=(dp[i][j]+dp[u][k])%mod;
			}
		}
		else dp[i][1]=1;
		for(int j=1;j<=siz[i];j++) S[i][j]=(S[i][j-1]+dp[i][j])%mod;
	}
	cout<<S[1][n];
	return 0;
} 
```
