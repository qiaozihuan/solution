考虑最后一次操作，即使 $a$ 非降前最后一步。此时删除唯一一个下降的即能使得 $a$ 非降。考虑统计有多少最后有且仅有一个下降位置的，选出长度为 $i$ 的序列的方案数。

正难则反，考虑计算出最后长度为 $i$ 的非降序列 $f_i$，$f_{i-1}\times(n-i+1)-f_i\times i$ 即为最后有且仅有一个下降位置的，选出长度为 $i$ 的序列的方案数。

考虑如何计算 $f_i$，考虑 $dp_{i,j}$ 表示看到 $i$ 位置选出 $j$ 个组成非降子序列的方案数。使用树状数组优化即可。总复杂度 $O(n^2\log n)$，可以通过。

```cpp
#include <bits/stdc++.h>
#define int long long
#define mid ((l+r)>>1)
#define lowbit(i) (i&(-i))
using namespace std;
const int mod=1e9+7;
int lsh[2005],a[2005];
struct bit{
	int f[2005];
	void change(int i,int cg){
		while(i<=2000){
			(f[i]+=cg)%=mod;
			i+=lowbit(i);
		}
	}
	int qry(int i){
		int ans=0;
		while(i){
			(ans+=f[i])%=mod;
			i-=lowbit(i);
		}
		return ans;
	}
}tree[2005];
int fac[2005];
signed main(){
	int n; cin>>n; for(int i=1;i<=n;i++) cin>>a[i],lsh[i]=a[i];
	bool ok=1; for(int i=1;i<n;i++) ok&=(a[i]<=a[i+1]);
	if(ok){
		cout<<1;
		return 0;
	}
	fac[0]=1; for(int i=1;i<=n;i++) fac[i]=fac[i-1]*i%mod;
	sort(lsh+1,lsh+n+1); for(int i=1;i<=n;i++) a[i]=lower_bound(lsh+1,lsh+n+1,a[i])-lsh;
	tree[0].change(1,1);
	for(int i=1;i<=n;i++){
		for(int j=n;j>=1;j--){
			tree[j].change(a[i],tree[j-1].qry(a[i]));
		}
	}
	int ans=0;
	for(int i=1;i<n;i++){
		(ans+=(tree[i].qry(n)*(n-i)%mod+mod-tree[i+1].qry(n)*(i+1)%mod)*fac[n-i-1])%=mod;
	}
	cout<<ans;
	return 0;
}
```
