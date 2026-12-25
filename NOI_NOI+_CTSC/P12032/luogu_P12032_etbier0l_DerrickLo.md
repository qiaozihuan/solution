先考虑什么样的序列 $a$ 是满足条件的，这里给出结论：即对于 $\forall 1\le i\le n$，均满足 $\displaystyle \max_{i=1}^{n}a_i\le a_i+1$。证明大概是，若不满足，那么必然存在 $(x,x-1,x-1,\ldots x-2)$ 或 $(x,x-k),k>1$ 这样的段，而经过操作后就无法再在这里出现 $x$。

那么考虑 dp。记 $f_{i,j}$ 表示 $\displaystyle\max_{k=1}^{i}a_k=j$ 的方案数，转移是容易的，但复杂度显然不对。那么考虑只记录关键点的 $f$，即修改为 $f_{i,j}$ 表示 $\displaystyle\max_{k=1}^{c_i}a_k=v_i+j$ 的方案数，那么考虑两个关键点之间的空位，我们钦定 $x$ 个位置为严格前缀最大值（即大于它前面的所有数），然后再选若干个数填入这些位置里，这里如果 $j=1$ 那么最后一个数必须为 $v_i+1$，那么这是两个组合数。然后再填两个位置中间的数，设这些数前面的位置填的是 $y$，则这些数能填 $y$ 或 $y-1$，方案数就是 $2^{c_i-c_{i-1}-1-x}$，所有乘起来即可。此时的组合数上标可能比较大，所以需要动态维护。时间复杂度 $\mathcal O(n)$。

```cpp
#include<bits/stdc++.h>
#define mod 1000000007
#define int long long
using namespace std;
int n,q,f[105][2],x[105],y[105],fac[5000005],inv[5000005],pw[5000005];
int ksm(int a,int b){
	int res=1;
	while(b){
		if(b&1)res=res*a%mod;
		a=a*a%mod,b>>=1;
	}
	return res;
}
signed main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n>>q,fac[0]=pw[0]=1;
	for(int i=1;i<=n;i++)fac[i]=fac[i-1]*i%mod,pw[i]=pw[i-1]*2%mod;
	inv[n]=ksm(fac[n],mod-2);
	for(int i=n-1;~i;i--)inv[i]=inv[i+1]*(i+1)%mod;
	for(int i=n;i;i--)inv[i]=inv[i]*fac[i-1]%mod;
	for(int i=1;i<=q;i++)cin>>x[i]>>y[i];
	f[1][0]=1;
	for(int i=2;i<=q;i++)for(int j=0;j<2;j++)for(int k=0;k<2;k++){
		if(y[i]+j<y[i-1]+k)continue;
		if(y[i]+j==y[i-1]+k){f[i][j]=(f[i][j]+f[i-1][k]*pw[x[i]-x[i-1]-1])%mod;continue;}
		int a1=1,a2=1;
		for(int o=0;o<x[i]-x[i-1];o++){
			if(o>j)a1=a1*(y[i]-y[i-1]-k-(o-j)+1)%mod*inv[o-j]%mod;
			if(o)a2=a2*(x[i]-x[i-1]-1-o+1)%mod*inv[o]%mod;
			if(!o&&j)continue;
			f[i][j]=(f[i][j]+f[i-1][k]*a1%mod*a2%mod*pw[x[i]-x[i-1]-1-o])%mod;
		}
	}
	cout<<(f[q][0]+f[q][1])%mod;
}
```
