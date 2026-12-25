先把 $n\le 3$ 的特殊情况判掉，这个直接去样例复制即可。

显然一个划分合法等价于其中存在一个点和所有其他点之间都有边。

引理：大小 $>1$ 的连通图必定存在至少一种划分方案。

证明：如果这个连通图存在度数为 $1$ 的节点，则选择与其相邻的节点 $u$ 及 $u$ 所有度数为 $1$ 的邻居，将其删去之后，剩下的若干个连通块大小都 $>1$，归纳即可。

否则先特判掉三元环的情况，此时找出图上所有点双连点分数，一定有方点只有至多一个度数 $>1$ 的相邻圆点。拉出这个点双，从那个度数 $>1$ 的点（如果没有则任选一个点）出发建 dfs 树，易证删掉任意一个最深的叶子到父亲的边都能保证图依然连通。

### $t=0$

随便找一个非叶子节点为根，然后发现叶子和它的父亲一定被划分在同一个连通块，把这些连通块删掉。

下证明如果剩下来还有节点，那么一定不满足条件。

任取一个剩下来的连通块，如果它是一个单点，那它的度数 $\ge 2$，而它相邻的任意一个被选出来的点集都能过来，显然方案不唯一。

否则，这个连通块本身就是一种方案，找到它的一个叶子，这个叶子一定有一个相邻的点集；用这个点集把它吞掉之后必定还有一种方案（易证），方案也不唯一。

这样统计答案就简单了，组合数选出非叶子节点，用 Cayley 公式算出这棵有标号无根树的方案数，然后用第二类斯特林数给剩下的节点定父亲即可。

### $t=1$

特判掉三元环以后，我们发现 $t=0$ 的性质依然有效，证明是类似的。

组合数选出非叶子节点，然后用第二类斯特林数给剩下的节点定父亲。

这里我们需要统计有标号无向连通图的个数，枚举第一个点所在连通块大小容斥即可。

时间复杂度 $O(n^2)$，注意实现不要使复杂度退化。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
const ll N=5007;
ll p,T,n,MOD,ans[N],C[N][N],S[N][N],F[N],G[N],fac[N];
ll qpow(ll x,ll k){
	ll sum=1;
	while(k){
		if (k&1) (sum*=x)%=MOD;
		(x*=x)%=MOD;k>>=1;
	}
	return sum;
}
namespace A{
	void solve(){
		for (int i=3;i<N;++i){
			for (int j=1;j*2<=i;++j){
				(ans[i]+=C[i][j]*qpow(j,max(0,j-2))%MOD*fac[j]%MOD*S[i-j][j])%=MOD;
			}
		}
		while(T--){
			cin>>n;
			if (n<=2) cout<<(n-1)%MOD<<'\n';
			else cout<<ans[n]<<'\n';
		}
	}
}
namespace B{
	void solve(){
		ans[3]=1;
		F[1]=G[1]=1;
		for (int i=2;i<N;++i){
			F[i]=G[i]=qpow(2,i*(i-1)/2);
			for (int j=1;j<i;++j) (F[i]+=(MOD-F[j])*C[i-1][j-1]%MOD*G[i-j])%=MOD;
		}
		for (int i=3;i<N;++i){
			for (int j=1;j*2<=i;++j){
				(ans[i]+=C[i][j]*F[j]%MOD*fac[j]%MOD*S[i-j][j])%=MOD;
			}
		}
		while(T--){
			cin>>n;
			if (n<=2) cout<<(n-1)%MOD<<'\n';
			else cout<<ans[n]<<'\n';
		}
	}
}
int main(){
	ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);
	cin>>T>>MOD>>p;
	if (MOD==1){
		while(T--) cout<<"0\n";return 0;
	}
	for (int i=0;i<N;++i) for (int j=C[i][0]=1;j<=i;++j) C[i][j]=(C[i-1][j]+C[i-1][j-1])%MOD;
	for (int i=S[0][0]=1;i<N;++i) for (int j=1;j<=i;++j) S[i][j]=(S[i-1][j-1]+j*S[i-1][j])%MOD;
	for (int i=fac[0]=1;i<N;++i) fac[i]=fac[i-1]*i%MOD;
	if (p==0) A::solve();
	else B::solve();
	return 0;
}
```
