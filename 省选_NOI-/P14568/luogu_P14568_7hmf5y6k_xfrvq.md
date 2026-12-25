纯 dp 无组合数做法。

插入 dp，到 $a_i$ 时考虑其在 $\{a_1,\cdots,a_i\}$ 中的排名 $x\in[1,i]$。$op=0$ 或 $1$ 时只需 $x=1$ 或 $i$。

对剩下两种限制，考虑扩充状态。$f_{i,l,r}$ 代表填了 $a_{1\cdots i}$，后面的数排名要在 $[l,r]\sube[1,i]$ 中。对每个 $j\in[l,r]$，$op=2$ 时转移 $f_{i,l,r}\to f_{i,j+1,r+1}$，$op=3$ 时转移 $f_{i,l,r}\to f_{i,l,j}$。

现在差分优化转移后是 $O(n^3)$ 的。发现记录 $r-l+1$ 以及 $l$ 是否为 $1$，$r$ 是否为 $i$，就可以代替记录 $l,r$。复杂度优化到 $O(n^2)$。

需要特判答案为 $0$ 情况。

```cpp
#include<bits/stdc++.h>
using namespace std;

#define rep(i,a,b) for(int i = (a);i <= (b);++i)
#define Rep(i,a,b) for(int i = (a);i >= (b);--i)

using ll = long long;

const int N = 5015;
const ll mod = 998244353;

int n,a[N];
ll f[2][N][2][2];
bool vis[4],flg;

void add(int i,int x,int y,int l,int r,ll z){
	if(l > r) return;
	(f[i][l][x][y] += z) %= mod;
	(f[i][r + 1][x][y] -= z) %= mod;
}

int main(){
	scanf("%d",&n);
	rep(i,1,n){
		scanf("%d",a + i);
		vis[a[i]] = 1;
		if(vis[2] && a[i] == 0) flg = 1;
		if(vis[3] && a[i] == 1) flg = 1;
	}
	if(flg) return puts("0"),0;
	f[0][1][1][1] = 1;
	rep(i,1,n){
		memset(f[i & 1],0,sizeof f[i & 1]);
		rep(j,1,i + 4) rep(x,0,1) rep(y,0,1){
			ll v = f[i & 1 ^ 1][j][x][y];
			if(a[i] == 0 && x) (f[i & 1][j + 1][x][y] += v) %= mod;
			if(a[i] == 1 && y) (f[i & 1][j + 1][x][y] += v) %= mod;
			if(a[i] == 2) add(i & 1,x,y,j,j,v),add(i & 1,0,y,1,j - 1,v);
			if(a[i] == 3) add(i & 1,x,y,j,j,v),add(i & 1,x,0,1,j - 1,v);
		}
		if(a[i] > 1) rep(j,1,i + 1) rep(x,0,1) rep(y,0,1) (f[i & 1][j][x][y] += f[i & 1][j - 1][x][y]) %= mod;
	}
	ll ans = 0;
	rep(j,1,n + 1) rep(x,0,1) rep(y,0,1) (ans += f[n & 1][j][x][y]) %= mod;
	printf("%lld\n",(ans + mod) % mod);
	return 0;
}
```
