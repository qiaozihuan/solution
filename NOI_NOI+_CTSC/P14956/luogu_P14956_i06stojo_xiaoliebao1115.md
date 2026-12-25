场切了，给出一种神秘做法。

---

$k=2$ 相当于没有相邻相同的方案数。

令 $f_i$ 为钦定有 $i$ 个数和左边相同的方案数，$g_i$ 为恰好，记 $tot=\sum a_i$。

假设 $b_1\sim b_n$ 为每一种字符相等的个数，满足 $\sum_{j=1}^n b_j=i$，相当于对于每个字符有 $a_j-b_j$ 个段，根据插板法，此时方案数为 $\frac{(tot-i)!}{\prod (a_j-b_j)!}\prod_{j=1}^n\binom{a_j-1}{b_j}$。

那么 $f_j$ 就是所有 $\sum_{j=1}^n b_j=i$ 的如上式子之和，对于某一个 $j$ 的贡献是 $\frac{\binom{a_j-1}{b_j}}{(a_j-b_j)!}$，可以直接背包求。

我们发现 $g_j$ 在 $f_i$ 中算了 $\binom{j}{i}$ 次，所以直接二项式反演，$ans=f_i\times (-1)^i$。

为了后续推导方便，我们对于 $a_j-b_j$ 做背包而不是 $b_j$，因为这样 $tot-i$ 被描述为一个值。

---

$k>2$ 显然无法直接容斥。

先考虑暴力，枚举每一个 $a_i$ 最后分成了几段，记 $h_{i,j}$ 表示将 $i$ 个相同字符分成了 $j$ 段，所有段长度都比 $k$ 小的分段方案数。假设枚举到 $a_i$ 最后变成了 $j$ 段，那么可以直接令 $a_i=j$ 然后用 $k=2$ 求，因为此时相当于所有相同段都不能相邻，最后乘上每个字符的 $h$ 系数再求和。

继续优化，考虑将多次求放在一起算。令 $k$ 表示 $a_i$ 最后分成的段数，$j$ 表示在这样的状态下 $a_i$ 被钦定出现了 $j$ 次相同，求出 $v_d$ 为所有满足 $k-j=d$ 的 $\frac{(-1)^j\times h_{a_i,k}\times \binom{k-1}{j}}{(k-j)!}$ 之和，于是可以以 $v_d$ 为系数去背包，最后只用乘上背包大小的阶乘。

$h_{i,j}$ 直接 DP 然后前缀和优化即可。

时间复杂度 $O((\sum a_i)^2)$。

---

代码应该比较清楚但和上文变量可能不太对应。
```cpp
#include<bits/stdc++.h>
using namespace std;
const int mod=998244353,nn=5005,mzhxi=5001;
int k,n;
int c[nn],f[nn],fac[nn],inv[nn],g[nn];
inline int poww(int x,int y){
	if(y==0) return 1;
	int g=poww(x,y/2);
	if(y&1) return 1ll*g*g%mod*x%mod;
	return 1ll*g*g%mod;
}
inline int C(int x,int y){
	if(x<0||y<0||x-y<0) return 0;
	return 1ll*fac[x]*inv[y]%mod*inv[x-y]%mod;
}
inline int mo(int x){
	if(x>=mod) x-=mod;
	if(x<0) x+=mod;
	return x;
}
inline void add(int &x,int z){x=mo(x+z);}
int a[nn],m,h[nn][nn],s[nn][nn],val[nn],v[nn];
inline int chk(int x,int y){if(x<0||y<0) return 0;return s[x][y];}
int main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n>>m;
	if(m==1){
		cout<<0<<endl;
		return 0;
	}
	h[0][0]=1;
	for(int j=1;j<=5000;j++){
		s[j-1][0]=h[j-1][0];
		for(int i=1;i<=5000;i++) s[i][j-1]=mo(s[i-1][j-1]+h[i][j-1]);
		for(int i=j;i<=5000;i++){
			h[i][j]=mo(s[i-1][j-1]-chk(i-m,j-1));
		}
	}
	int bf=0;
	for(int i=1;i<=n;i++){
		cin>>a[i];
		if(a[i]){
			bf+=a[i];
			c[++k]=a[i];
		}
	}
	n=bf;
	fac[0]=1;
	for(int i=1;i<=mzhxi;i++) fac[i]=1ll*fac[i-1]*i%mod;
	inv[mzhxi]=poww(fac[mzhxi],mod-2);
	for(int i=mzhxi-1;i>=0;i--) inv[i]=1ll*inv[i+1]*(i+1)%mod;
	f[0]=1;
	for(int i=1;i<=k;i++){
		for(int j=1;j<=c[i];j++) val[j]=h[c[i]][j];
		for(int j=0;j<=c[i];j++) v[j]=0;
		for(int j=0;j<c[i];j++){
			for(int k=j+1;k<=c[i];k++){
				if(j&1) add(v[k-j],(mod-1ll*val[k]*C(k-1,j)%mod*inv[k-j]%mod)%mod);
				else add(v[k-j],1ll*val[k]*C(k-1,j)%mod*inv[k-j]%mod);
			}
		}
		for(int j=0;j<=n;j++){
			if(f[j]){
				for(int ki=0;ki<=c[i];ki++){
					if(v[ki]) add(g[j+ki],1ll*f[j]*v[ki]%mod);
				}
			}
		}
		for(int j=0;j<=n;j++) f[j]=g[j],g[j]=0;
	}
	int ans=0;
	for(int i=0;i<=n;i++){
		f[i]=1ll*f[i]*fac[i]%mod;
		add(ans,f[i]);
	}
	cout<<ans<<endl;
	return 0;
}
```
