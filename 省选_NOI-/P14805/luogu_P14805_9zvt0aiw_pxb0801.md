## 暴力

首先考虑 $O(n^4)$ 的暴力。

考虑枚举中位数，但是因为每个弹珠的速度不一样，所以还要枚举是哪个弹珠。

设这个弹珠到终点的时间为 $t$，那么需要满足其他弹珠有一半到终点的时间不超过 $t$。

直接设 $f_{i,j}$ 表示前 $i$ 个弹珠有 $j$ 个到终点的时间不超过 $t$ 的方案数。直接背包就是 $O(n^2)$，加上前面的枚举就是 $O(n^4)$。

## 正解

我们发现背包每次只是要把枚举的这个弹珠去掉，那么直接上回退背包即可。

时间复杂度 $O(n^3)$。

## code

::::success[code]

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int mod=1e9+7;
int n,m,a[505],v[505],nn,nw[505];
ll p[505],invp[505],f[505],pn,ans;
struct node{
	int x,v,id;
}t[250005];
bool cmp(node x,node y){
	return 1ll*x.x*y.v<1ll*y.x*x.v;
}
ll power(ll x,int k){
	ll cnt=1;
	for(int i=k;i;i>>=1){
		if(i&1) cnt=cnt*x%mod;
		x=x*x%mod;
	}
	return cnt;
}
void add(int x){
	for(int i=m;i>=1;i--){
		f[i]=(f[i]*p[n-x]+f[i-1]*p[x])%mod;
	}
	f[0]=f[0]*p[n-x]%mod;
}
void del(int x){
	f[0]=f[0]*invp[n-x]%mod;
	for(int i=1;i<=m;i++){
		f[i]=(f[i]-f[i-1]*p[x]%mod+mod)%mod*invp[n-x]%mod;
	}
}
int main(){
	cin>>n>>m;
	for(int i=1;i<=n;i++){
		scanf("%d",&a[i]);
		a[i]=-a[i];
		p[i]=i*power(n,mod-2)%mod;
		invp[i]=n*power(i,mod-2)%mod;
	}
	for(int i=1;i<=m;i++){
		scanf("%d",&v[i]);
		for(int j=1;j<=n;j++){
			t[++nn]={a[j],v[i],i};
		}
	}
	sort(t+1,t+nn+1,cmp);
	f[0]=1;
	for(int i=1;i<=m;i++){
		add(0);
	}
	for(int i=1;i<=nn;i++){
		del(nw[t[i].id]);
		ans=(ans+t[i].x*power(t[i].v,mod-2)%mod*f[m/2])%mod;
		nw[t[i].id]++;
		add(nw[t[i].id]);
	}
	ans=ans*power(n,mod-2)%mod;
	cout<<ans<<endl;
	return 0;
}
```

::::
