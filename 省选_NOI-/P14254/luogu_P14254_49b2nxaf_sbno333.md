如果选的两个点深度不一样，那么交上深度大的那个必然取不到小深度，所以选的所有点深度相同。

然后就很好处理，枚举选的每种深度，然后把这些点拿出来，不包含跟的子树必然是从当前到子树最大深度的所有深度构成的集合，只要选完 $k$ 个点还剩，根的子树就能取到最低深度。

假设一号子树的最大深度为 $t$。

剩下选择的节点的最大深度必然不低于 $t$。

并且剩下的至少一个为 $t$。

可以随便选减去剩下的都大于 $t$。

我们只关心最大深度深度 $t$ 的节点个数和大于 $t$ 的节点个数。

随便选容易排列处理。

都大于 $t$ 显然也随便处理。

但是注意根所在子树。

都大于 $t$ 的情况存在当且仅当最大深度比 $t$ 大的点至少 $k$ 个。

然后就是 $k-1$ 个点在这些中随便选。

排列非常好推导，这里不再赘述。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int mod=998244353;
int jc[1000009];
int ny[1000009];
int ksm(int a,int b){
	int ans;
	ans=1;
	while(b){
		if(b&1){
			ans*=a;
			ans%=mod;
		}
		a*=a;
		a%=mod;
		b>>=1;
	}
	return ans;
}
int c(int n,int m){
	return jc[n]*ny[m]%mod*ny[n-m]%mod;
}
int dep[1000009];
int son[1000009];
int fa[1000009];
int n;
int inn=0;
int x[1000009];
int y[1000009];
vector<int> v[1000009];
int z[1000009];
signed main(){
	//freopen("divide6.in","r",stdin);
	//freopen("divide.out","w",stdout);
	std::ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	jc[0]=1;
	for(int i=1;i<=1000000;i++){
		jc[i]=jc[i-1]*i%mod;
	}
	ny[1000000]=ksm(jc[1000000],mod-2);
	for(int i=999999;i>=0;i--){
		ny[i]=ny[i+1]*(i+1)%mod;
	}
	int k;
	cin>>n>>k;
	dep[1]=1;
	son[1]=1;
	int g;
	g=1;
	for(int i=2;i<=n;i++){
		cin>>fa[i];
		dep[i]=dep[fa[i]]+1;
		son[i]=1;
		g=max(g,dep[i]);
	}
	for(int i=n;i>=1;i--){
		son[fa[i]]=max(son[fa[i]],son[i]+1);
	}
	for(int i=1;i<=n;i++){
		v[dep[i]].push_back(son[i]);
	}
	for(int i=1;i<=g;i++){
		int m;
		m=0;
		for(auto c:v[i]){
			z[++m]=c;
		}
		sort(z+1,z+1+m);
		int xx;
		xx=0;
		for(int i=m;i>=1;i--){
			xx++;
			if(z[i]!=z[i-1]){
				++inn;
				x[inn]=xx;
				y[inn]=m-i+1-xx;
				xx=0;
			}
		}
	}
	int ans;
	ans=0;
	for(int i=2;i<=inn;i++){
		if(x[i]+y[i]<k+1){
			continue;
		}
		ans+=x[i]*c(x[i]+y[i]-1,k-1)%mod*jc[k-1]%mod;
		ans%=mod;
		if(y[i]>=k){
			ans-=x[i]*c(y[i],k-1)%mod*jc[k-1]%mod;
			ans+=mod;
			ans%=mod;
		}
	}
	cout<<ans;
	return 0;
}
```
