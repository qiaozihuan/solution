# Solution

提供一个非常容易想到，常数很小，复杂度为 $O(n^5)$ 的解法。我在十五分钟之内完成了此题。

> @Purslane：这道题应该是 $O(n^4)$ 之类的做法。

> @LitDarkness：你不觉得 $O(n^4)$ 很浪费吗。我写了 $O(n^6)$，常数为 $\dfrac{1}{7!}$，过了。

很显然本题就是求有多少种删数的方案能把所有数删光。设 $f_{l,r,k}$ 为将 $[l,r]$ 这段区间里面的数删光光，用了 $k$ 次删的操作（这是因为合并的时候要乘上 $\dbinom{k_1+k_2}{k_1}$ 来处理序列合并的答案），并且最后一次是删掉了（原来序列中的）$l$ 到 $r$ 中的所有颜色与 $a_l$、$a_r$ 相等的数的方案总数。$g_{l,r,k}$ 为把 $l$ 和 $r$ 中的数删光，用了 $k$ 步的方案数。

考虑用区间 DP 计算 $f_{l,r,k}$。这部分并不困难，扫描一遍 $l+1$ 到 $r$ 中的所有数，如果与 $a_{l}$ 相等就可以决定它是否最后一步删，而那些最后一步删掉的数之间夹的数都要用 $g_{l',r'}$ 加入答案。（具体的设 $tmp_{t,k}$ 为 $t$ 是最后一个决定最后删的数，用了 $k$ 步的方案数）

计算 $g_{l,r,k}$ 更加简单。枚举一个后缀用 $f_{t,r,k_1}$ 计算，另一个前缀用 $g_{l,t-1,k-k_1}$ 计算即可（注意乘上组合数）。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=55,MOD=1e9+7;
int n,C[MAXN][MAXN],a[MAXN],frac[MAXN],f[MAXN][MAXN][MAXN],g[MAXN][MAXN][MAXN];
int tmp[MAXN][MAXN];
int main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n; ffor(i,1,n) cin>>a[i];
	frac[0]=1; ffor(i,1,n) frac[i]=1ll*i*frac[i-1]%MOD;
	ffor(i,0,n) {C[i][0]=1;ffor(j,1,i) C[i][j]=(C[i-1][j]+C[i-1][j-1])%MOD;}
	ffor(i,1,n) f[i][i][1]=1,g[i][i][1]=1;
	ffor(len,2,n) for(int l=1,r=len;r<=n;l++,r++){
		if(a[l]==a[r]) {
			ffor(i,l,r) ffor(k,0,len-1) tmp[i][k]=0;
			tmp[l][0]=1;
			ffor(i,l+1,r) if(a[i]==a[l]) {
				ffor(lst,l,i-2) ffor(k1,0,len-1) ffor(k2,0,min(r-lst,len-1-k1)) tmp[i][k1+k2]=(tmp[i][k1+k2]+1ll*tmp[lst][k1]*g[lst+1][i-1][k2]%MOD*C[k1+k2][k1])%MOD;
				int lst=i-1; ffor(k1,0,len-1) tmp[i][k1]=(tmp[i][k1]+tmp[lst][k1])%MOD;
			}
			ffor(k,0,len-1) f[l][r][k+1]=tmp[r][k];
		}
		ffor(k,1,len) g[l][r][k]=(g[l][r][k]+f[l][r][k])%MOD;
		ffor(lst,l,r-1) ffor(k1,1,lst-l+1) ffor(k2,1,r-lst) g[l][r][k1+k2]=(g[l][r][k1+k2]+1ll*g[l][lst][k1]*C[k2+k1][k1]%MOD*f[lst+1][r][k2])%MOD;
	}
	int ans=0;
	ffor(i,1,n) ans=(ans+g[1][n][i])%MOD;
	cout<<ans;
	return 0;
}
```

AHOI 2024 RP++！
