# Solution

显然限制为：两个数 $i$ 和 $j$ 满足 $i < j$ 且 $|p_i - p_j| \neq 1$，则这两个数在最终序列中的顺序 $i'$ 和 $j'$ 应当满足 $i'<j'$。实际上我们在求一个 DAG 的拓扑序数。

发现我们只需要保证对于每个数 $i$，满足 $j < i$ 且 $p_j \le p_i$ 且 $p_j \neq p_i - 1$ 的 $j$ 的个数在变换前后不变即可。（这个相当于给拓扑序一个更加容易判断的形式。）

注意到对于所有的奇数，两两之间必然有连边，所以奇数的顺序实际上是确定的，对于偶数也是如此。

所以你把两条链归并一下就行了，随便 DP。复杂度 $O(n^2)$。

```cpp
#include<bits/stdc++.h>
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=5000+10,MOD=1e9+7;
int T,n,h[MAXN],pre[MAXN][MAXN],dp[MAXN][MAXN],ori[MAXN],scnt[MAXN];
int main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>T;
	while(T--) {
		cin>>n;
		ffor(i,1,n) cin>>h[i],ori[i]=0,scnt[i]=-1;
		ffor(i,0,n) ffor(j,0,n) pre[i][j]=dp[i][j]=0;
		dp[0][0]=1;
		ffor(i,1,n) ffor(j,1,i-1) if(h[j]<=h[i]&&h[j]!=h[i]-1) ori[i]++;	
		vector<int> jid,oid;
		jid.push_back(0),oid.push_back(0);
		ffor(i,1,n) {
			if(h[i]%2==0) {
				for(auto p:oid) if(h[p]<=h[i]) scnt[i]++;
				oid.push_back(i);	
			}
			else {
				for(auto p:jid) if(h[p]<=h[i]) scnt[i]++;
				jid.push_back(i);	
			}
		}
		ffor(i,1,n) {
			if(h[i]%2==1) ffor(j,1,oid.size()-1) pre[i][j]=pre[i][j-1]+(h[oid[j]]<h[i]-1);
			else ffor(j,1,jid.size()-1) pre[i][j]=pre[i][j-1]+(h[jid[j]]<h[i]-1);
		}
		ffor(i,0,oid.size()-1) ffor(j,0,jid.size()-1) {
			if(i&&pre[oid[i]][j]+scnt[oid[i]]==ori[oid[i]]) dp[i][j]=dp[i-1][j];
			if(j&&pre[jid[j]][i]+scnt[jid[j]]==ori[jid[j]]) dp[i][j]=(dp[i][j]+dp[i][j-1])%MOD;
		}
		cout<<dp[oid.size()-1][jid.size()-1]<<'\n';
	}
	return 0;
}
```
