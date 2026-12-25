延迟钦定类计数 dp。

首先容易得到一个结论：前 $i$ 个人至多用前 $i+1$ 个景区。

考虑每个人去的景区形成的序列最后长什么样子。我们可以把它刻画成若干个区间，每个区间 $[l,r]$ 满足 $[l,r-1]$ 的所有人 $c_i=l$，而 $r$ 位置的人 $c_i\neq l$，那么他们最终会填上编号为 $[l,r]$ 中的景区。

接着我们发现，我们在所有 $c_i=l$ 的人中选 $r-l$ 个去填是容易的，但是在所有 $c_i\neq l$ 的人中选一个人去填，我们不知道这个人会不会对后面的有什么影响。

因此考虑延迟钦定。每次开了一个段，先不填这个段的最后一个人，最后剩下的人乘全排列去填就好。

问题接踵而至：剩下的人如果有人 $c_i=l$，而我又把他填在了这个位置，不就不合法了吗？

因此需要考虑容斥。

设 $f_{i,j}$ 表示前 $i$ 个景区有 $j$ 个没有填的权值和。

枚举新开的区间长度 $k$，设 $c_i=l$ 的有 $t_{c_i}$ 个，那么 $k\le t_{c_i}+1$，所以复杂度正确。

转移考虑两种：

- $f_{i,j}\rightarrow f_{i+k,j+1}$，此时不管最后一个数填什么，并且让 $j+1$。
- $f_{i,j}\rightarrow f_{i+k,j}$，此时钦定最后一个数还是 $l$，也就是这种属于不合法的情况，需要减掉。

还要额外考虑一种情况：最后一段可能不完整，因为不需要最后一个数收尾了。

时间复杂度 $O(n^2)$。

::::success[code]
```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int mod=998244353;
int n,c[5005],t[5005],a[5005],b[5005],mul[5005][5005],f[5005][5005],mul2[5005],ans;
int fac[5005],C[5005][5005];
int main(){
	fac[0]=C[0][0]=1;
	for(int i=1;i<=5000;i++){
		fac[i]=(ll)fac[i-1]*i%mod;
		C[i][0]=C[i][i]=1;
		for(int j=1;j<i;j++){
			C[i][j]=(C[i-1][j-1]+C[i-1][j])%mod;
		}
	}
	cin>>n;
	for(int i=1;i<=n;i++){
		scanf("%d",&c[i]);
		if(c[i]<=5000) t[c[i]]++;
	}
	for(int i=1;i<=n;i++){
		scanf("%d",&a[i]);
	}
	for(int i=1;i<=n;i++){
		scanf("%d",&b[i]);
	}
	for(int i=1;i<=n;i++){
		mul[i][i-1]=1,mul[i][i]=((ll)a[i]*i+b[i])%mod;
		ll tmp=1;
		for(int j=i+1;j<=n;j++){
			tmp=tmp*((ll)a[j-1]*j%mod+b[j-1])%mod;
			mul[i][j]=tmp*((ll)a[j]*i%mod+b[j])%mod;
		}
		mul2[i]=1;
		for(int j=i;j<=n;j++){
			mul2[i]=mul2[i]*((ll)a[j]*(j+1)%mod+b[j])%mod;
		}
	}
	f[0][0]=1;
	for(int i=0;i<n;i++){
		for(int j=0;j<=i;j++){
			for(int k=0;k<=t[i+1]&&i+k+1<=n;k++){
				f[i+k+1][j+1]=(f[i+k+1][j+1]+(ll)f[i][j]*C[t[i+1]][k]%mod*fac[k]%mod*mul[i+1][i+k+1])%mod;
				if(k<t[i+1]) f[i+k+1][j]=(f[i+k+1][j]+(ll)(mod-1)*f[i][j]%mod*C[t[i+1]][k+1]%mod*fac[k+1]%mod*mul[i+1][i+k+1])%mod;
			}
			if(i+t[i+1]>=n){
				int k=n-i;
				ans=(ans+(ll)f[i][j]*fac[j]%mod*C[t[i+1]][k]%mod*fac[k]%mod*mul2[i+1])%mod;
			}
		}
	}
	for(int j=0;j<=n;j++){
		ans=(ans+(ll)f[n][j]*fac[j])%mod;
	}
	cout<<ans<<endl;
	return 0;
}
```
::::
