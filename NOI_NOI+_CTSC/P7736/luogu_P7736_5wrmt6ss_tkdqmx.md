我们先将各路径的贡献拆开，考虑其中两条路径的贡献。

![](https://pic2.zhimg.com/v2-606432051b9d2c53bb1a8b5780004111_1440w.jpg)

令 $a_i<a_j$ ，则若 $b_i>b_j$ 则路径交点为奇数，否则路径交点为偶数。

于是扩展到整个序列，则对于 $(a_1\rightarrow b_{p_1},a_2\rightarrow b_{p_2},\cdots,a_n\rightarrow b_{p_n})$：

若排列 $p$ 的逆序对个数为奇数，则总路径交点为奇数，否则路径交点为偶数。

所以答案为 $\sum_{(S,p)^*}(-1)^{t(p)}$，即为 LGV 引理在 $\omega(p)=1$ 时的特殊形式。

所以通过递推求出所有 $e(u,v)$ 表示 $u\rightarrow v$ 的路径条数后，消行列式即可。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define N 205
#define int long long
#define add(x,y) (x)=((x)+(y))%mod
#define del(x,y) (x)=((x)-(y)+mod)%mod
vector<int> v[N][N];
const int mod=998244353;
int t,k,n[N],m[N],e[N][N],dp[N][N];
int quick_pow(int x,int y,int res=1){
	for(;y;x=x*x%mod,y>>=1)  if(y&1)  res=res*x%mod;
	return res;
}
int inv(int x){return quick_pow(x,mod-2);}
void solve(int ans=1){
	cin>>k;
	for(int i=1;i<=k;i++)  cin>>n[i];
	for(int i=2;i<=k;i++)  cin>>m[i];
	for(int i=2;i<=k;i++){
		for(int j=1;j<=n[i];j++)  v[i][j].clear();
		for(int j=1,a,b;j<=m[i];j++){
			cin>>a>>b;
			v[i][b].push_back(a);
		}
	}
	for(int i=1;i<=n[1];i++){
		for(int j=1;j<=n[1];j++)  dp[1][j]=(i==j);
		for(int j=2;j<=k;j++){
			for(int u=1;u<=n[j];u++)  dp[j][u]=0;
			for(int u=1;u<=n[j];u++)
				for(auto x:v[j][u])
					add(dp[j][u],dp[j-1][x]);
		}
		for(int j=1;j<=n[1];j++)  e[i][j]=dp[k][j];
	}
	for(int i=1;i<=n[1];i++){
		int pos=i;
		while(pos<n[1]&&!e[pos][i])  pos++;
		if(pos!=i)  swap(e[pos],e[i]),ans=mod-ans;
		for(int j=i+1;j<=n[1];j++){
			int tmp=e[j][i]*inv(e[i][i])%mod;
			for(int k=i;k<=n[1];k++)
				del(e[j][k],e[i][k]*tmp%mod);
		}
		ans=ans*e[i][i]%mod;
	}
	return cout<<ans<<"\n",void();
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(nullptr),cout.tie(nullptr);
	cin>>t;while(t--)  solve();
}
```
