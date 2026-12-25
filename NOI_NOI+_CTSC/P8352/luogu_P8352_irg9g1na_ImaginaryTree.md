# [P8352 小 N 的独立集](https://www.luogu.com.cn/problem/P8352) 题解

## 0 题目大意
一个 $n$ 个点的树（随机的），每个点都被在 $[1,k]$ 之间赋随机权，求对于 $\forall i \in [1,nk]$，该树的最大独立集大小为 $i$ 的赋值方案数。

## 1 当 $n^k\leq 1000$ 时
不说了。暴力枚举每一种情况即可。

期望得分 $25$ pts。
## 2 当 $ n\leq 100$ 时，
首先传统的最大独立集是树形 DP：$f[u][0/1]$ 表示以 $u$ 为根的子树里，$u$ 选或不选的最优方案，答案为 $\max\{f[1][0],f[1][1]\}$。

这里要求的是使得答案为 $\max\{f[1][0],f[1][1]\}$ 的方案数，一个明显的 dp 套 dp：令 $g[u][f_0][f_1]$ 表示以 $u$ 为根的子树内，dp 值为 $f_0, f_1$ 的方案数。

容易得出转移方程：$g[u][f_0][f_1]=\sum\limits_{v\in S}\sum\limits_{v_0=0}^{nk}\sum\limits_{v_1=0}^{nk}g[v][v_0][v_1]\cdot g[u][f_0-\max\{v_0,v_1\}][f_1-v_0]$，其中 $S$ 表示 $u$ 的儿子编号集合。

至于转移方程怎么来的，~~请读者自证~~参考最大独立集的转移方程以及乘法原理即可。

而根据树形 dp 基础知识，我们知道可以把 push 改为 pull，时间复杂度会少一只 $O(n)$。

所以时间复杂度 $O(n^4 k^4)$。期望得分 $60$ pts。
## 3 当 $n\leq 1000, k\leq 5$ 时，
本蒟蒻认为较难的 Trick。

修改最大独立集的状态：$f[u][1]$ 表示以 $u$ 为根的子树里，$u$ **选或不选**（原来是必须选！）的最优方案。

此时我们有 $f[u][1]\geq f[u][0]$，同时修改 $g$ 数组的定义：$g[u][dp][de]$ 表示以 $u$ 为根的子树内，$f[u][0]=dp$，$f[u][1]=dp+de$ 的方案数。

则明显 $de\leq k$，再加上上面的转移类似修改，即可 AC 本题了。

$\color{#30BFA7}\Large\texttt{Talk is cheap, show my code.}$

```cpp
#include<bits/stdc++.h>
#define ll long long
#define ull unsigned long long
#define rep(i,l,r) for(register ll i=(l);i<=(r);++i)
#define Rep(i,l,r) for(register ll i=(r);i>=(l);--i)
#define all(x) x.begin(),x.end()
using namespace std;
namespace IO{
	const int sz=1<<22;
	char a[sz+5],b[sz+5],*p1=a,*p2=a,*t=b,p[105];
	inline char gc(){
		return p1==p2?(p2=(p1=a)+fread(a,1,sz,stdin),p1==p2?EOF:*p1++):*p1++;
	}
	template<class T> void gi(T& x){
		x=0; char c=gc();
		for(;c<'0'||c>'9';c=gc());
		for(;c>='0'&&c<='9';c=gc())
			x=x*10+(c-'0');
	}
	inline void flush(){fwrite(b,1,t-b,stdout),t=b; }
	inline void pc(char x){*t++=x; if(t-b==sz) flush(); }
	template<class T> void pi(T x,char c='\n'){
		if(x<0) pc('-'),x=-x;
		if(x==0) pc('0'); int t=0;
		for(;x;x/=10) p[++t]=x%10+'0';
		for(;t;--t) pc(p[t]); pc(c);
	}
	struct F{~F(){flush();}}f;
}
using IO::gi;
using IO::pi;
const ll N=1009,MOD=1e9+7;
ll gu[N*5][7],g[N][N*5][7],cnt[N*5],sz[N],n,k;
vector<ll> to[N];
void dfs(ll u,ll fa){
	sz[u]=1;
	rep(du,1,k)g[u][0][du]=1;
	for(ll i=0;i<to[u].size();i++){
		ll v=to[u][i];
		if(v==fa)continue;
		dfs(v,u);
		memset(gu,0,sizeof(gu));
		rep(u0,0,k*sz[u])rep(du,0,k)if(g[u][u0][du])
			rep(v0,0,k*sz[v])rep(dv,0,k)if(g[v][v0][dv]){
				ll A=u0+v0+dv,B=u0+du+v0;
				gu[A][max(A,B)-A]=(gu[A][max(A,B)-A]+g[v][v0][dv]*g[u][u0][du]%MOD)%MOD;
			}
		memcpy(g[u],gu,sizeof(gu));
		sz[u]+=sz[v];
	}
}
int main(){
//	freopen(".in","r",stdin);
//	freopen(".out","w",stdout);
	cin>>n>>k;
	rep(i,2,n){
		ll u,v;
		cin>>u>>v;
		to[u].push_back(v);
		to[v].push_back(u);
	}
	dfs(1,0);
	rep(u0,0,k*n)rep(du,0,k){
		cnt[u0+du]+=g[1][u0][du];
//		rep(i,1,n)cout<<i<<" "<<u0<<" "<<du<<" "<<g[i][u0][du]<<endl;
	}
	rep(u0,1,k*n)cout<<cnt[u0]%MOD<<endl;
	return 0;
}
```
