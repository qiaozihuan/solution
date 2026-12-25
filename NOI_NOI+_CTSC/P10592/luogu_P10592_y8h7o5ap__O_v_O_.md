模拟赛 T3，感觉不是很难想但我为啥不会。

首先考虑非降后，还能继续操作的情况。

有个显然的 dp，设 $f_{i,j}$ 为以 $i$ 结尾，长为 $j$ 的方案数，转移显然，$f_{i,j}=\sum_{k=1}^{i=1} [a_k\le a_i] f_{i,j-1}$，初始状态为  $f_{i,1}=1$。很显然树状数组维护即可。

然后令 $g_j=\sum_{i=1}^n f_{i,j}$，即长为 $j$ 的子序列数量，那么这个版本的答案为 $\sum_{i=1}^n g_i\times (n-i)!$，因为在子序列之外的可以任意安排顺序。

考虑加上限制，就是不能任意时间终止。

很显然，一个长为 $i$ 的子序列在这个版本不能被计数但在原本能计数是因为他被一个长为 $i+1$ 的子序列完全包含，且最后 $i+1$ 被保留，设这样有 $j$ 个。

很显然，$j=g_{i+1}\times (i+1)$，因为每个长为 $i+1$ 的子序列包含了 $i+1$ 个长为 $i$ 的子序列。

那么设 $h_i=g_i\times (n-i)!$，答案为 $\sum_{i=1}^n h_i-h_{i+1}\times (i+1)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long

const int N=2e3+5,mod=1e9+7;
int n,a[N],f[N][N],fac[N],g[N];
vector<int> v;

struct BIT{
	#define lowbit(x) x&-x
	int c[N];
	void add(int x,int y){
		for(;x<=n;x+=lowbit(x)) (c[x]+=y)%=mod;
	}
	int ask(int x){
		int res=0;
		for(;x>=1;x-=lowbit(x)) (res+=c[x])%=mod;
		return res;
	}
}c[N];

signed main(){
	ios::sync_with_stdio(0),cin.tie(0);
	cin>>n;
	fac[0]=1;for(int i=1;i<=n;i++) fac[i]=fac[i-1]*i%mod;
	for(int i=1;i<=n;i++){
		cin>>a[i];
		v.push_back(a[i]);
	}
	sort(v.begin(),v.end());v.erase(unique(v.begin(),v.end()),v.end());
	for(int i=1;i<=n;i++) a[i]=lower_bound(v.begin(),v.end(),a[i])-v.begin()+1;
	for(int i=1;i<=n;i++){
		f[i][1]=1;
		for(int j=2;j<=i;j++) f[i][j]=c[j-1].ask(a[i]);
		for(int j=1;j<=i;j++) c[j].add(a[i],f[i][j]);
	}
	for(int i=1;i<=n;i++) for(int j=1;j<=n;j++) (g[i]+=f[j][i])%=mod;
	int res=0;
	for(int i=1;i<=n;i++) (res+=g[i]*fac[n-i]%mod-g[i+1]*(i+1)%mod*fac[n-i-1]%mod+mod)%=mod;
	cout<<res; 
	return 0;
}
```
