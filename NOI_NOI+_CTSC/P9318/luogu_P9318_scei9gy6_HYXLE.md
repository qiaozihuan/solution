## [P9318 EGOI 2022 Lego Wall](https://www.luogu.com.cn/problem/P9318)

考虑两种时间复杂度侧重点不同的 dp。

第一种：

​	设 $f_{i,j}$ 表示考虑前 $i$ 列，一共有 $j$ 个地方凸出了一个到第 $i+1$ 列的方案数。

​	则有转移：
$$
f_{i,j} = \sum_{k=1}^{m-1} f_{i-1,k} \times \begin{pmatrix}
 m-k\\
j
\end{pmatrix}
$$
时间复杂度 $O(nm^2)$

第二种：

定义 $g_i$ 表示忽略限制摆前 $i$ 列， 且 $h=$1 时的方案数。

显然有 $g_i = g_{i-1} + g_{i-2}$。

发现当忽略限制时，每一行的摆放是独立的。	

所以说当 $h \ne 1$ 时，忽略限制摆前 $i$ 列的摆放方案数为 $g_i^h$。

设 $f_i$ 表示按照限制去摆前 $i$ 列的方案数。

那么转移可以这么去分析：$总方案数 - 不合法方案数$。

显然总方案数为 $g_i^h$，那么不合法的方案数显然是这样的：枚举一个 $j$，表示前 $j$ 列合法，后 $i-j$ 列不合法。

那么有：
$$
f_i = g_i^h - \sum_{j=1}^{i-1} f_j \times g_{i-j}
$$
时间复杂度为 $O(n^2)$。

将这两种做法用复杂度分治即可做到 $O(nm^{4/3})$。

### code

```cpp
#include<bits/stdc++.h>
#define ll long long
#define R register
using namespace std;
const int N=2.5e5+5,mod=1e9+7;
inline ll qmul(ll a,ll b){
	ll ans=1;
	while(b){
		if(b&1)ans=ans*a%mod;
		a=(a*a)%mod;b>>=1;
	}
	return ans;
}
ll fac[N],inv[N];
inline void init(int x){
	fac[0]=fac[1]=inv[0]=inv[1]=1;
	for(R int i=2;i<=x;++i)fac[i]=fac[i-1]*i%mod;
	inv[x]=qmul(fac[x],mod-2);
	for(R int i=x-1;i>1;--i)inv[i]=inv[i+1]*(i+1)%mod;
}
inline ll C(ll a,ll b){
	if(a<b||b<0||a<0)return 0;
	return fac[a]*inv[b]%mod*inv[a-b]%mod;
}
int n,m;
ll f[2][N],g[N],tmp[N];
int main(){
	ios::sync_with_stdio(0);cin.tie(0),cout.tie(0);
	init(N-5);cin>>n>>m;
	if(n==1)return cout<<1,0;
	if(n<=1ll*m*m){
		tmp[1]=1,tmp[2]=2;
		for(R int i=3;i<=n;++i)tmp[i]=(tmp[i-1]+tmp[i-2])%mod;
		for(R int i=1;i<=n;++i)g[i]=qmul(tmp[i],m);
		for(R int i=1;i<=n;++i){
			f[1][i]=g[i];
			for(R int j=1;j<i;++j)f[1][i]=(f[1][i]-g[i-j]*f[1][j]%mod+mod)%mod;
		}
		cout<<f[1][n];
	}else{
		for(R int i=0;i<=m;++i)f[1][i]=C(m,i);
		for(R int i=2;i<=n;++i){
			for(R int j=0;j<=m;++j)f[i&1][j]=0;
			for(R int j=0;j<=m;++j){
				for(R int k=1;k<m;++k){
					f[i&1][j]=(f[i&1][j]+f[i-1&1][k]*C(m-k,j)%mod)%mod;
				}
			}
		}
		ll res=0;
		for(R int i=1;i<=m;++i)res=(res+f[n-1&1][i])%mod;
		cout<<res;
	}
	return 0;
}
```
