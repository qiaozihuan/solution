# Solution

被 Reunite 拉过来看的一道题。

考虑枚举有 $k$ 个行和为 $2$，则有 $n+k-m$ 个列和为 $2$。

考虑一共有 $n+k$ 和盒子与 $n+k$ 个球，分别表示行和列，要把这些球放进盒子里面，显然有 $(n+k)!$ 种方法。

但是显然不能让同一行对应的两个盒子装同一列对应的两个球，因此需要对这一部分容斥，单次容斥复杂度为 $O(n)$。

容斥结束之后，考虑同一行和同一列对应的球与盒子互不区分，因此要乘上 $(\dfrac{1}{2})^{n-m+2k}$。

复杂度 $O(n^2)$。

```cpp
#include<bits/stdc++.h>
#define int long long
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=6000+10,MOD=1e9+7,I2=(MOD+1)/2;
int n,m,t=6000,C[MAXN][MAXN],pw[MAXN],pw2[MAXN],frac[MAXN];
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>m;
	ffor(i,0,t) {
		C[i][0]=1;
		ffor(j,1,i) C[i][j]=(C[i-1][j]+C[i-1][j-1])%MOD;	
	}
	pw[0]=1,pw2[0]=1,frac[0]=1;
	ffor(i,1,t) frac[i]=frac[i-1]*i%MOD,pw2[i]=pw2[i-1]*2%MOD,pw[i]=pw[i-1]*I2%MOD;
	int ans=0;
	ffor(i,0,n) {
		int ch=i,cl=n+i-m,mul=0;
		if(cl<0||cl>m) continue ;
		ffor(j,0,min(ch,cl)) {
			int D=1-2*(j%2);
			mul=(mul+D*C[ch][j]*C[cl][j]%MOD*frac[n+i-2*j]%MOD*frac[j]%MOD*pw2[j])%MOD;
		}
		mul=mul*pw[ch+cl]%MOD;
		ans=(ans+mul*C[n][ch]%MOD*C[m][cl]%MOD)%MOD;
	}
	cout<<(ans%MOD+MOD)%MOD;
	return 0;
}
```
