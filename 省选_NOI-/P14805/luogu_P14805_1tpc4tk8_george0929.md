我是奶龙，一开始看成位置不能重复，推出来带组合数的 DP，完全不能优化。

想了想发现没有任何能刻画中位数的式子，故枚举取到中位数的球的编号和位置，设这个球到达 $0$ 的时间为 $t$，其余球需要满足一半到达 $0$ 的时间不超过 $t$（如果存在相等的 $t$ 需要随意固定一个偏序关系）。

设第 $i$ 个球有 $cnt_i$ 个位置满足【时间不超过 $t$】的限制，那么直接进行背包可以做到 $O(n^2)$，总共 $O(n^4)$。

考虑动态维护，按时间顺序枚举中位数，这样每次会修改恰好一个点的 $cnt$，做背包撤销即可，复杂度 $O(n^3)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
const ll mod=1e9+7;
ll ksm(ll a,ll b){
	ll res=1;
	while(b){
		if(b&1) res=res*a%mod;
		a=a*a%mod;
		b/=2;
	}
	return res;
}
int n,m,x[505],v[505];
ll f[255],cnt[505],inv[505];
struct node{
	int i,j;
}mt[250005];
bool cmp(node p,node q){
	int xx=x[p.i],vx=v[p.j];
	int xy=x[q.i],vy=v[q.j];
	return 1ll*xx*vy<1ll*xy*vx;
}
void del(int t){
	for(int j=0;j<=m/2;j++){
		if(j) f[j]=(f[j]-f[j-1]*cnt[t]%mod+mod)%mod;
		f[j]=f[j]*inv[n-cnt[t]]%mod;
	}
}
void add(int t){
	for(int j=m/2;j>=0;j--){
		f[j]=f[j]*(n-cnt[t])%mod;
		if(j) f[j]=(f[j]+f[j-1]*cnt[t]%mod)%mod;
	}
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin>>n>>m;
	for(int i=1;i<=n;i++) cin>>x[i],x[i]=-x[i];
	for(int i=1;i<=m;i++) cin>>v[i];
	for(int i=1;i<=n;i++) inv[i]=ksm(i,mod-2);
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			mt[(i-1)*m+j]={i,j};
		}
	}
	sort(mt+1,mt+1+n*m,cmp);
	f[0]=1;
	for(int i=1;i<=m;i++) add(i);
	ll res=0;
	for(int i=1;i<=n*m;i++){
		int u=mt[i].i,t=mt[i].j;
		del(t);
		res=(res+f[m/2]*x[u]%mod*ksm(v[t],mod-2)%mod)%mod;
		cnt[t]++;
		add(t);
	}
	cout<<res*ksm(ksm(n,m),mod-2)%mod<<"\n";
	return 0;
}
```
