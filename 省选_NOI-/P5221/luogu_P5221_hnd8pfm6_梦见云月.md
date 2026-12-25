💤

数学题。

$$\prod_{i=1}^n \prod_{j=1}^n \dfrac{\operatorname{lcm(i,j)}}{\gcd(i,j)}$$

$$\prod_{i=1}^n \prod_{j=1}^n \dfrac{ij}{\gcd^2(i,j)}$$

设:

$$m=\prod_{i=1}^n \prod_{j=1}^n \gcd(i,j)$$

答案就是 $\dfrac{(n!)^{2n}}{m^2}$。

考虑怎么求 $m$。

枚举 $d$ 为 $\gcd$。

经典的，$ad,bd\le n$ 且 $\gcd(a,b)=1$。

设 $p=\lfloor {\dfrac{n}{d}}\rfloor$，我们实际要求的是多少个二元组 $(a,b)$，满足 $a,b<p$ 且 $\gcd(a,b)=1$。

考虑欧拉函数，则有：

$$S_p=2\sum_{i=1}^p \varphi(i)-1$$

$S_p$ 就是合法二元组的数量，正确性比较明显。

那么：

$$m=\prod_{d=1}^n d^{S{(n/d)}}$$

指数可以整除分块，每个区间用阶乘和逆元处理一下就好。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int mod=104857601; 
int n;
int jc[1000005];
int inv[1000005];

inline int ksm(int a,int x){
	int res=1;
	while (x){
		if (x&1){
			res=(long long)res*a%mod;
		}
		a=(long long)a*a%mod;
		x>>=1;
	}
	return res;
}
int phi[1000005];
int pri[1000005];
int tot;
int vis[1000005];


signed main(){
	cin>>n;
	jc[0]=1;
	for (int i=1;i<=n;i++){
		jc[i]=(long long)jc[i-1]*i%mod;
	}
	inv[n]=ksm(jc[n],mod-2);
	for (int i=n-1;i>=0;i--){
		inv[i]=(long long)inv[i+1]*(i+1)%mod;
	}
	phi[1]=1;
	for (int i=2;i<=n;i++){
		if (!vis[i]){
			pri[++tot]=i;
			phi[i]=i-1;
		}
		for (int j=1;j<=tot && i*pri[j]<=n;j++){
			vis[i*pri[j]]=1;
			if (i%pri[j]==0){
				phi[i*pri[j]]=phi[i]*pri[j];
				break;
			}
			else{
				phi[i*pri[j]]=phi[i]*phi[pri[j]];
			}
		}
	}
	for (int i=1;i<=n;i++){
		phi[i]=((long long)phi[i-1]+phi[i])%(mod-1);
	}
	int m=1;
	for (int l=1,r;l<=n;l=r+1){
		r=n/(n/l);
		m=(long long)m*ksm((long long)jc[r]*inv[l-1]%mod,2*phi[n/l]-1)%mod;
	}
	m=(long long)m*m%mod;
	m=ksm(m,mod-2);
	cout<<(long long)m*ksm(jc[n],2*n)%mod;
	return 0; 
} 
```
