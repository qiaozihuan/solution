大潘小潘向前 p 是一道极具深度和思维美感的佳题，完美体现组合数学中的暴力美学。

首先容易想到把序列按下降位置分割成若干段，要求每段区间不降，设 $g(l,r)$ 表示区间 $[l,r]$ 非降的合法方案数。同时用 $F(k)$ 表示把整个序列分成 $k$ 个不降段的合法方案数。

设 $A_i$ 表示序列中恰好有 $i$ 个下降位置的合法方案数。若序列恰好有 $i$ 个下降位置，这 $i$ 个必须分割，其余 $n-1-i$ 位置可以任选切开。因此切 $k$ 段时，除去强制的 $i$ 个切点外，还要从 $n-1-i$ 个非下降位置中选 $k-1-i$ 个切点，得

$F(k)=\sum_{d=0}^{k-1}A_i\binom{n-1-i}{k-1-i}$。

二项式反演得

$A_{k-1}=\sum_{j=1}^{k}(-1)^{k-j}\binom{n-j}{k-j}F(j)$。

难点在 $g(l,r)$。固定区间 $[l,r]$，用 $L_l(x)$ 表示 $a_l=x$ 且区间 $[l,r]$ 内部非降、满足各位置限制的方案数，则 $g(l,r)=\sum_{x=1}^{up_l}L_l(x)$，
其中 $up_l$ 是位置 $l$ 的取值上界。

对 $L_l(x)$ 的转移：设当前区间 $[l+1,r]$ 的最小有效上界为 $d=\min_{i\in[l+1,r]}up_i$，加入位置 $l$ 后新上界 $d=\min(up_l,d)$。要求 $a_l=x\le a_{l+1}=y$，于是 $L_l(x)=\sum_{y=x}^{d}L_{l+1}(y),\qquad x\in[1,d]$。
这是对 $L_{l+1}$ 做后缀和。由于不降序列计数本质上是组合数，$L_l(x)$ 在有效值域上可表示为关于 $x$ 的多项式，因此改用二项式基 $L_l(x)=\sum_{i}c_i\binom{x-1}{i}$。
由朱世杰恒等式 $\sum_{y=x}^{d}\binom{y-1}{i}=\binom{d}{i+1}-\binom{x-1}{i+1}$，
立即得到后缀和后的新系数 
$b_0=\sum_{i=0}^{\deg}c_i\binom{d}{i+1},\qquad b_{i+1}=-c_i$，
多项式次数 $+1$，然后更新,最后 $g(l,r)=\sum_{x=1}^{d}L_l(x)=\sum_{i=0}^{\deg}c_i\binom{d}{i+1}$。


复杂度所有区间共 $O(n^3)$。区间 dp 也是 $O(n^3)$，反演 $O(n^2)$，总复杂度 $O(n^3)$。

::::success[参考实现]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define rep(i,x,y) for (int i=(x);i<=(y);i++)
#define rep2(i,x,y) for (int i=(x);i<(y);i++)
#define rec(i,x,y) for(int i = (x);i;i = (y))
#define dow(i,x,y) for (int i=(x);i>=(y);i--)
#define mp make_pair
#define fi first
#define se second
#define pb push_back
#define mt empty
#define siz(x) ((int)(x).size())
#define all(x) (x).begin(),(x).end()
#define fil(a,b) memset((a),(b),sizeof(a))
#define int long long
#define ull unsigned long long
#define N 505
#define inf 0x3f3f3f3f3f3f3f3f
#define p 998244353
#define ciallo return 0;
int f[N][N],g[N][N],n,m,v,up[N],inv[N],C[N][N],ans[N];
void pre(){
	inv[1] =1;
	rep(i,2,N)inv[i] = p - (p/i) *inv[p%i]%p;
	rep(i,0,N-1) {C[i][0] = C[i][i] = 1;
		rep(j,1,i-1) C[i][j] = (C[i - 1][j - 1] + C[i - 1][j])%p;}
}

signed main(){
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	pre();
	int t;cin >> t;while(t--){
		cin >> n >> m >> v;
		fil(f,0);fil(g,0);fil(ans,0);
		rep(i,1,n) up[i] = v;
		rep(i,1,m){int x,y;cin >> x >> y;up[x] = y;}
		int a[n+5],b[n+5],c1[n+5],c2[n+5];
		rep(i,1,n){
			int d = up[i],deg = 0;a[0] = 1;g[i][i] = d;
			dow(j,i-1,1){
				int d1 = d,d2 = min(d,up[j]);
				c1[0] = 1;
				rep(k,1,deg+1)
					if(d1<k)c1[k] = 0;
					else c1[k] = c1[k-1] * (d1 - k + 1)%p *inv[k]%p;
				c2[0] = 1;
				rep(k,1,deg+2)
					if(d2<k)c2[k] = 0;
					else c2[k] = c2[k-1] * (d2 - k +1)%p *inv[k]%p;
				d = d2;
				int b0 = 0;rep(j,0,deg)b0 = (b0 + a[j]*c1[j+1]%p)%p;
				b[0] = b0;
				rep(k,1,deg+1) b[k] = (p-a[k-1])%p;
				deg++;
				rep(k,0,deg) a[k] = b[k];
				rep(k,0,deg) g[j][i] = (g[j][i] + a[k]*c2[k+1]%p)%p;
			}
		}
		f[0][0] = 1;
		rep(i,1,n)
			rep(j,1,i){	int cnt = 0;	
				rep(k,1,i)
					cnt = (cnt+f[k-1][j-1] * g[k][i])%p;
					f[i][j] = cnt;}
		rep(i,1,n) {
			int res = 0;
			rep(j,1,i) {
			if ((i - j) & 1) 
		    	res -= 1ll * f[n][j] * C[n - j][i - j] % p;
			else res = (res + 1ll * f[n][j] * C[n - j][i - j])% p;
		    }
		    res = (res % p + p) % p;
		    ans[i] = res;
		}
		rep(i,1,n)cout << ans[i] << " ";cout << endl;
	}
	ciallo
}
```

::::
