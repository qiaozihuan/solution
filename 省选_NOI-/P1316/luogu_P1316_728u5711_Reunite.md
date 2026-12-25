入门容斥。

## 一
----

可以发现，不同长度的子串，其贡献是独立的，所以可以先枚举子串长度，然后考虑对于长度为 $len$ 的子串对答案的贡献。

因为 $n$ 很小，这个 $20$ 看起来就很像状压的样子，不过这里只需要对于每个 $len$，二进制枚举其**一定**出现的串头位置。因为直接做的话会有重复，所以考虑容斥。

现在问题转化为，已知在哪些位置一定是我们钦定出现的串头（也就是压状态的 $s$），和枚举的子串长度 $len$，对答案有哪些贡献。直接状压加并查集，得到没有约束的位置有 $cnt$ 个，则贡献为：

$$(-1)^{popcount(s)}\times m^{cnt}$$

时间复杂度为 $O(n^22^n\alpha(n))$，因为常数小所以跑的飞快。当然我觉得精细实现的话可以做到 $O(n \log_2{n}2^n\alpha(n))$。

## 二
---
```cpp
#include <cstdio>
#include <cstring>
#include <algorithm>
#define ll long long
#define int long long
#define mod 1000000007
using namespace std;

int n,m;
ll pw[25],ans;
int fa[25];

int Find(int x){return fa[x]==x?x:fa[x]=Find(fa[x]);}

inline void work(int len){
	for(int s=1;s<(1<<(n-len+1));s++){
		for(int i=1;i<=len;i++) fa[i]=i;
		int a[25],tt=0,mp[25]={0};
		for(int i=1;i<=n;i++)
			if(s&(1<<(i-1))) a[++tt]=i;
		for(int i=1;i<=tt;i++)
			for(int j=1;j<=len;j++) mp[a[i]+j-1]|=(1<<j);
		int ss=0;
		for(int i=1;i<=n;i++){
			int xx[25]={0},mm=0;
			for(int j=1;j<=len;j++)
				if(mp[i]&(1<<j)) xx[++mm]=j;
			for(int j=2;j<=mm;j++){
				int u=Find(xx[1]),v=Find(xx[j]);
				if(u!=v) fa[u]=v;
			}
		}
		for(int i=1;i<=n;i++) ss+=(mp[i]==0);
		for(int i=1;i<=len;i++) ss+=(Find(i)==i);
		ans=(ans+pw[ss]*(tt&1?1:-1)+mod)%mod;
	}
}

inline ll calc(ll x,int k){
	ll tmp=1;
	while(k){
		if(k&1) tmp=tmp*x%mod;
		x=x*x%mod;
		k>>=1;
	}
	return tmp;
}

signed main(){
	scanf("%d%d",&n,&m);
	pw[0]=1;
	for(int i=1;i<=n;i++) pw[i]=pw[i-1]*m%mod;
	for(int i=1;i<=n;i++) work(i);
	printf("%lld\n",ans*calc(calc(m,n),mod-2)%mod);

	return 0;
}

```
