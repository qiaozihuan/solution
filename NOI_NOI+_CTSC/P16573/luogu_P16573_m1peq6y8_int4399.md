题意：给你 $m$ 个物品，每个物品有三个参数形如 $(p_i,s_i,c_i)$，记当前的高度为 $x$，那么使用第 $i$ 个物品的代价为 $c_i$，然后令 $x\gets \max(p_i-1,x-s_i)$，对于每个 $a_i$，求把 $a_i$ 变成 $0$ 的代价。 

首先令 $p_i\gets p_i-1$，操作变为 $\max(p_i,x-s_i)$。我们在没有 $p$ 限制的前提下考虑一个暴力，就是设 $f_{j}$ 表示把 $j$ 变为 $0$ 的最小代价，这个直接 dp 即可，复杂度 $O(nV)$。

考虑加上 $p$ 的限制，我们分段转移，每次多考虑一个物品即可，复杂度仍为 $O(nV)$。

考虑优化，同样先不考虑 $p$ 的限制。我们发现 $V$ 很大，但考虑这样一个的情况：假设我们的操作序列后的 $x$ 构成序列 $S$，我们记性价比最高，即 $\min(\frac{c_i}{s_i})$ 的物品为 $t$，如果 $S$ 中存在两个点 $a,b$ 满足 $s_t\mid (S_a-S_b)$，那么我们把这中间一段替换为 $t$ 一定不劣，证明显然。

那么由此可以得出，除了物品 $t$，剩余物品加起来至多选 $\max s$ 个。否则一定存在 $S_x,S_y$ 在模 $s_t$ 意义下同余，这与刚才的结论矛盾。那么其余物品最多只会占 $\max s^2$ 的大小，我们只对这些物品做容量为 $\max s^2$ 的 dp 即可，我们显然只会把每个物品做一次背包，复杂度降到 $O(m s^2)$。

有了 $p$ 的限制，和暴力类似，我们对于当前的一大段，只需要对前 $s^2$ 的位置做 dp，后面的位置我们一定是选 $t$ 把它填满。因此可以算。对于 $n$ 个回答，我们排完序后边做边回答即可。总复杂度 $O(n\log n+ms^2)$。

```
#include<bits/stdc++.h>
#define int long long
#define F(i,a,b) for(int i=(a);i<=(b);i++)
const int N=5e5+5,INF=1e18;
using namespace std;
struct query{int a,id;}b[N];
struct cow{int p,s,c;}c[N];
int T,n,m,V,f[N],g[N],pos,s,co,lst,ans[N];
int calc(int x,int res=0){
	if(x>lst+V){int p=(x-lst-V-1)/s+1;x-=p*s,res+=p*co;}
	return res+f[x-lst];
}void solve(){
	V=lst=0,pos=1,s=co=-1;
	cin>>n;F(i,1,n) cin>>b[i].a,b[i].id=i;
	sort(b+1,b+1+n,[](query x,query y){return x.a<y.a;});
	cin>>m;F(i,1,m) cin>>c[i].p>>c[i].s>>c[i].c,V=max(V,c[i].s),c[i].p--;V*=V;
	sort(c+1,c+1+m,[](cow x,cow y){return x.p<y.p;});
	F(i,0,V) f[i]=g[i]=INF;
	F(i,1,m){
		if(s==-1||s*c[i].c<c[i].s*co) s=c[i].s,co=c[i].c;
		if(i==1){f[0]=0;F(j,1,V) f[j]=f[max(0ll,j-s)]+co;}
		else{
			F(j,0,V) g[j]=min(calc(c[i].p+j),g[max(0ll,j-c[i].s)]+c[i].c);
			lst=c[i].p;if() s=c[i].s,co=c[i].c;
			F(j,0,V) f[j]=g[j],g[j]=INF;
		}while(pos<=n&&(i==m||b[pos].a<c[i+1].p)) ans[b[pos].id]=calc(b[pos].a),pos++;
	}F(i,1,n) cout<<ans[i]<<' ';cout<<'\n';
}signed main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>T;
	while(T--) solve();
	return 0;
}
```
