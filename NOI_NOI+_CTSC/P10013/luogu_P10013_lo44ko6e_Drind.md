[tobie](https://www.luogu.com.cn/user/192044) 大神的题解真的是神了！但是因为语言太简练了，我们都没看懂......我好不容易看懂了，就对大神的题解做个解释吧！

首先我们要对于每个点 $x$ 求出 $x$ 在拓扑序的第 $i$ 位时的方案数，这样才能统计答案。那么我们就要对于每个 $x$ 单独计算。因为只有根到 $x$ 这一条链上的点，才会被要求在拓扑序里出现在 $x$ 前面，所以我们考虑从 $x$ 一路计算到根，这里就应该使用动态规划解决了。

注意！注意！接下来的内容里，$u$ 字母和 $x$ 字母表示的东西完全不同！！！$u$ 是 dp 状态里，处理到哪个节点。而 $x$ 是我们先前钦定的一个点，现在正在计算关于 $x$ 的答案。

我们设状态为 $f_{u,i}$，代表现在处理到这条链上的 $u$ 节点（注意是从下往上的），在只考虑 $u$ 的子树的情况下，已经有 $i$ 个点的拓扑序小于 $x$ 的方案数。这样，转移方程就是：

$$f_{fa_u,j+k} \gets f_{u,j}\times \dbinom{j+k-1}{j}\times \dbinom{siz_{fa_u}-j-k-1}{siz_u-j-1}\times C$$

详细解释一下这个方程，乘的第一个组合数大致意思就是把考虑 $u$ 的时候，在 $x$ 前面的 $j$ 个数插入在目前的 $j+k-1$ 个数字里。第二个组合数同理，是把 $x$ 后面的数插进来。而最后的 $C$ 代表 $fa_u$ 整个子树里除了 $u$ 的子树以外所有部分的拓扑序总数，这个可以用一次树形 dp 算出来，先不在这里讲了。

初值的话，就是 $f_{x,0}$ 的值为 1。统计答案的话，$f_{1,i}$ 的值代表最终 $x$ 的拓扑序为 $i+1$，乘 $b_{i+1}$ 加入答案即可。

但是如果我们这么做，就是类似于在树上做了 $n$ 次树上背包，单次背包复杂度是平方，所以总复杂度是 $O(n^3)$，我们不能接受。观察这个式子，虽然我们确定了一个 $x$，是作为 dp 起点，但是整个 dp 过程跟这个 $x$ 并没有关系，所以很多次 dp 我们都在做无用功。如果我们能从上往下做，复杂度就正确了。

在这里，我们对于每次 dp 交换起点和终点，也就是说初值为 $dp_{1,i}=b_{i+1}$，答案为 $dp_{x,0}$，然后从上往下 dp，这样我们就可以在 $O(n^2)$ 的复杂度内解决这个问题。

具体证明的话，感性理解一下，可以把每个状态看成一个点，然后转移方程看成一条边，最后我们要求从 $s$ 到 $t$ 所有路径乘积和，这个是可以反过来做的。

最后填一下前面的坑，如何树形 dp 算子树内有多少种拓扑序。我们设 $g_u$ 为子树 $u$ 内拓扑序数量，那么从 $v\in son_u$ 转移到 $u$ 的方程就是一个多重集排列：

$$f_u= \frac{(siz_u-1)!}{\prod_vsiz_v!}\prod_v f_v$$

如果我们要剔除 $u$ 的某一个子树，就把他的贡献除掉即可，具体详见代码。

```cpp
// Problem: P10013 [集训队互测 2023] Tree Topological Order Counting
// Contest: Luogu
// URL: https://www.luogu.com.cn/problem/P10013
// Memory Limit: 512 MB
// Time Limit: 1000 ms
// 
// Powered by CP Editor (https://cpeditor.org)

#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=2e5+10;
const int p=1e9+7;
int _abs(int x){if(x<0) return -x; return x;}

struct node{
	int to,nxt;
}edge[N*2]; int head[N],cnt;
void add(int u,int v){
	edge[++cnt].to=v;
	edge[cnt].nxt=head[u];
	head[u]=cnt;
}
void adde(int u,int v){
	add(u,v); add(v,u);
}

int fac[N],ifac[N];
int qpow(int a,int index){
	int ans=1;
	while(index){
		if(index&1) ans=ans*a%p;
		a=a*a%p; index>>=1;
	}
	return ans;
}

void init(int n){
	fac[0]=ifac[0]=1;
	for(int i=1;i<=n;i++) fac[i]=fac[i-1]*i%p;
	ifac[n]=qpow(fac[n],p-2);
	for(int i=n-1;i>=1;i--) ifac[i]=ifac[i+1]*(i+1)%p;
}
int C(int n,int m){
	if(n<0||m<0||n<m) return 0;
	return fac[n]*ifac[m]%p*ifac[n-m]%p;
}

int f[N],siz[N],g[5010][5010],F[N];
void dfs1(int u){
	f[u]=1; siz[u]=1;//f是拓扑序数量
	for(int i=head[u];i;i=edge[i].nxt){
		int v=edge[i].to; dfs1(v);
		siz[u]+=siz[v];
		f[u]=f[u]*f[v]%p*ifac[siz[v]]%p;
	}
	f[u]=f[u]*fac[siz[u]-1]%p;
}

void dfs2(int u){
	F[u]=g[u][0]*f[u]%p;//先统计答案
	for(int i=head[u];i;i=edge[i].nxt){
		int v=edge[i].to;
		int tmp=f[u]*fac[siz[v]]%p*fac[siz[u]-siz[v]-1]%p*qpow(f[v]*fac[siz[u]-1]%p,p-2)%p;//这个就是方程里的C，可以注意一下这里是如何把子树 v 的贡献除掉的。
		for(int j=0;j<siz[v];j++){
			for(int k=1;k<=siz[u]-siz[v];k++){
				g[v][j]=(g[v][j]+C(j+k-1,j)%p*C(siz[u]-j-k-1,siz[v]-j-1)%p*g[u][j+k]%p*tmp%p)%p;//上文提到的转移方程
			}
			
		}
		dfs2(v);
	}
}

inline void fake_main(){
	int n; cin>>n;
	for(int i=2;i<=n;i++){
		int f; cin>>f;
		add(f,i);
	}
	for(int i=0;i<n;i++) cin>>g[1][i];
	dfs1(1); dfs2(1);
	for(int i=1;i<=n;i++) cout<<F[i]<<" "; cout<<"\n";
}

signed main(){
	init(N-10);
	ios::sync_with_stdio(false);
	int t; t=1;
	while(t--) fake_main();
}
```
