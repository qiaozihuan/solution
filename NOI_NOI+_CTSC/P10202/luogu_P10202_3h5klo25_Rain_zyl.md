## 题目大意

给定一个权值为颜色的序列，你每次可以选择一段颜色相同的区间并将其删除，删除后两边会接上。求将区间删空的操作序列总数。

## 题目分析

哇这题题解区居然都是 $O(n^6)$ 的做法，来个正经的 $O(n^5)$ 题解。

- 思考：状态设计

显然考虑区间 dp。设 $dp_{l,r}$ 表示把区间 $[l,r]$ 删空的方案数。然后枚举最后一次删除的最右边的点，发现转移时要考虑操作的顺序，所以多记录一维 $k$ 表示所用次数，转移时乘以一个组合数即可。
- 讨论：状态转移

最后一次删除可能是单独删除，也可能是和左边的最后一次操作合并。判断能不能合并只要多记录一维 $c$ 表示最后一次操作的颜色是 $c$ 即可。

枚举区间，枚举左右两边操作次数，枚举最后一次操作的点，然后 $O(1)$ 转移，总复杂度 $O(n^5)$。

似乎是道水紫？这通过率和难度可以评蓝了。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define L(x) xd[x].l
#define R(x) xd[x].r
#define mid (l+r>>1)
#define lc(x) L(x),l,mid
#define rc(x) R(x),mid+1,r
#define OK Ll<=l&&r<=Rr
#define Root 1,1,n
#define rep(x,y,z) for(int x=(y);x<=(z);x++)
#define per(x,y,z) for(int x=(y);x>=(z);x--)
#define repn(x) rep(x,1,n)
#define repm(x) rep(x,1,m)
#define pb push_back
#define e(x) for(int i=h[x],y=to[i];i;i=nxt[i],y=to[i])
#define E(x) for(auto y:p[x])
#define Pi pair<int,int>
#define ui unsigned int
inline int read(){int s=0,w=1;char c=getchar();while(c<48||c>57) {if(c=='-') w=-1;c=getchar();}while(c>=48&&c<=57)s=(s<<1)+(s<<3)+c-48,c=getchar();return s*w;}
inline void pf(ll x){if(x<0) putchar('-'),x=-x;if(x>9)pf(x/10);putchar(x%10+48);}
using namespace std;
const int N =5e1+5,M=1e6+5,inf=(1LL<<31)-1,mod=1e9+7;
const ll llf=2e18;
inline void add(int &a,int b){((a+=b)>=mod) and (a-=mod);}
inline int Add(int a,int b){return add(a,b),a;}
inline int mul(int a,int b){return 1LL*a*b%mod;}
inline void Mul(int &a,int b){a=mul(a,b);}
inline void red(int &a,int b){add(a,mod-b);}
inline int Red(int a,int b){return red(a,b),a;}
inline int qp(int a,int b){if(!b)return 1;int c=qp(a,b>>1);Mul(c,c);if(b&1)Mul(c,a);return c;}
inline int INV(int x){return qp(x,mod-2);}
int n,a[N],dp[N][N][N],g[N][N][N][N];
int fac[N],iv[N];
inline void prep(){
	fac[0]=1;rep(i,1,N-5)fac[i]=mul(fac[i-1],i);
	iv[N-5]=INV(fac[N-5]);
	per(i,N-6,0)iv[i]=mul(iv[i+1],i+1);
} 
inline int C(int x,int y){
	if(x<0||y<0||x<y)return 0;
	return mul(fac[x],mul(iv[y],iv[x-y]));
}
inline void Main(){
	n=read(),prep();
	repn(i)a[i]=read(),dp[i][i][1]=1,g[i][i][1][a[i]]=1,dp[i+1][i][0]=1;dp[1][0][0]=1;
	rep(len,2,n){
		rep(l,1,n-len+1){
			int r=l+len-1;
			rep(m,l,r){
				rep(kl,0,m-l)rep(kr,0,r-m){
					add(dp[l][r][kl+kr+1],mul(C(kl+kr,kl),mul(dp[l][m-1][kl],dp[m+1][r][kr])));
					add(g[l][r][kl+kr+1][a[m]],mul(C(kl+kr,kl),mul(dp[l][m-1][kl],dp[m+1][r][kr])));
					add(dp[l][r][kl+kr],mul(C(kl+kr-1,kl-1),mul(g[l][m-1][kl][a[m]],dp[m+1][r][kr])));
					add(g[l][r][kl+kr][a[m]],mul(C(kl+kr-1,kl-1),mul(g[l][m-1][kl][a[m]],dp[m+1][r][kr])));
				}
			}
		}
	}
	int ans=0;
	repn(i)add(ans,dp[1][n][i]);
	cout <<ans;
}
signed main(){
	int T=1;
	while(T--)Main();
	return 0;
}
```
