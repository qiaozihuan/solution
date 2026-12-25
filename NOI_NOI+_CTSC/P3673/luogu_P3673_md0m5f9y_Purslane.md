# Solution

设 $0$ 为黑点，$1$ 为白点。

最后形成了若干个基环树森林。

可能产生矛盾的地方是环上，因此我们需要保证环上有偶数个黑点。

由于 $n$ 很小，可以直接暴力枚举环上点的大小，做背包问题。

最后假如有 $x$ 个点在环上，根据 Prufer 序列，有 $n^{n-x-1}x$ 种方式连成基环树。

复杂度 $O(n^5)$。

```cpp
#include<bits/stdc++.h>
#define int long long
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MOD=998244353,MAXN=51;
int n,ans,_0,_1,dp[MAXN][MAXN][MAXN][MAXN],frac[MAXN],inv[MAXN],C[MAXN][MAXN]; 
string S;
int qpow(int base,int p) {int ans=1;if(p<0) p+=MOD-1;while(p) {if(p&1) ans=ans*base%MOD;base=base*base%MOD,p>>=1;}return ans;}
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>S,n=S.size(),S="&"+S;
	ffor(i,1,n) if(S[i]=='0') _0++; else _1++;
	dp[_1][_0][0][0]=1;
	ffor(i,0,n) {C[i][0]=1;ffor(j,1,i) C[i][j]=(C[i-1][j]+C[i-1][j-1])%MOD;}
	frac[0]=1; ffor(i,1,n) frac[i]=frac[i-1]*i%MOD;
	inv[n]=qpow(frac[n],MOD-2); roff(i,n-1,0) inv[i]=inv[i+1]*(i+1)%MOD;
	int lx=0,ly=0;
	ffor(x,0,n) ffor(y,0,n) if((x||y)&&y%2==0) {
		ffor(a,0,n) ffor(b,0,n) {
			dp[a][b][x][y]=(dp[a][b][x][y]+dp[a][b][lx][ly])%MOD;
			int ta=a,tb=b,mul=1;
			ffor(c,1,min(x?a/x:n,y?b/y:n)) {
				mul=mul*C[ta][x]%MOD*C[tb][y]%MOD*frac[x+y-1]%MOD;
				ta-=x,tb-=y;
				dp[ta][tb][x][y]=(dp[ta][tb][x][y]+dp[a][b][lx][ly]*mul%MOD*inv[c])%MOD;	
			}
		}
		lx=x,ly=y;
	}
	ffor(x,0,n) ffor(y,0,n) if(dp[x][y][lx][ly]) ans=(ans+qpow(n,x+y-1)*(n-x-y)%MOD*dp[x][y][lx][ly])%MOD;
	cout<<ans;
	return 0;
}
```
