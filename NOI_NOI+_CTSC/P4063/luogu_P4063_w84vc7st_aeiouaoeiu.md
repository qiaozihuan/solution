考虑顺推时会发生什么。

假设现在决策 $a_i$，前一个数是 $x$，得到的上下界为 $L,R$，$a_i$ 可以取 $[L,\min(R,r_i)]$ 中任意一个整数。

现在如果确定了 $a_i$，$L,R$ 分别会有什么变化？如果 $a_i$ 落在 $(L,x)$ 中，有 $L\to L',x\to R'$；如果 $a_i$ 落在 $(x,r)$ 中，有 $x\to L',R\to R'$；如果 $a_i$ 落在 $L,x,R$ 中任意一个，由于 $L,x,R$ 都在之前出现过，$L',R'$ 会锁定为一个单独的值。

发现每一次决策都只与 $L,R,x$ 有关，于是进行 dp，把 $L,R,x$ 都扔进状态里。$a_i$ 落在 $L,x,R$ 中任意一个的转移是 $\mathcal{O}(1)$ 的，无需额外处理。对于剩下两种情况，则有转移 $f_{L,R,x}\to f'_{L,x,y}(L<y<x),f_{L,R,x}\to f'_{x,R,y}(x<y<R)$，发现转移均形如一个区间，直接差分处理即可。

时间复杂度：$\mathcal{O}(nR^3)$，其中 $R=\max r_i$。

```cpp
#include<bits/stdc++.h>
#define pb emplace_back
#define mp make_pair 
#define pob pop_back
using namespace std;
typedef long long ll;
typedef double db;
const ll maxn=157,ee=1e18,p=998244353;
ll n,a[maxn],f[maxn][maxn][maxn],g[maxn][maxn][maxn],ans;
void add(ll &a,ll b){a=(a+b>=p)?(a+b-p):(a+b);}
void mul(ll &a,ll b){a=(a>b)?(a-b):(a+p-b);}
int main(void){
	//freopen("data.in","r",stdin); 
	//freopen("data.out","w",stdout);
	ios::sync_with_stdio(0),cin.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++) cin>>a[i];
	for(int i=1;i<=a[1];i++) f[0][151][i]=1;
	for(int i=2;i<=n;i++){
		memset(g,0,sizeof(g));
		for(ll L=0,l,r,c;L<=151;L++)for(ll R=L;R<=151;R++)for(ll x=L;x<=R;x++){
			c=f[L][R][x];
			if(!c) continue;
			l=L+1,r=min(x-1,a[i]);
			if(l<=r) add(g[L][x][l],c),mul(g[L][x][r+1],c);
			l=x+1,r=min(R-1,a[i]);
			if(l<=r) add(g[x][R][l],c),mul(g[x][R][r+1],c);
			if(L<=a[i]&&L) add(g[L][L][L],c),mul(g[L][L][L+1],c);
			if(R<=a[i]&&R<=150&&L!=R) add(g[R][R][R],c),mul(g[R][R][R+1],c);
			if(x<=a[i]&&L!=x&&R!=x) add(g[x][x][x],c),mul(g[x][x][x+1],c);
		}
		for(ll L=0;L<=151;L++)for(ll R=L;R<=151;R++)for(ll x=L;x<=R;x++) add(g[L][R][x],g[L][R][x-1]);
		memcpy(f,g,sizeof(f));
	}
	for(ll L=0;L<=151;L++)for(ll R=L;R<=151;R++)for(ll x=L;x<=R;x++) add(ans,f[L][R][x]);
	cout<<ans<<"\n";
	return 0;
}
```
