### Solution 

**提供一种不用回滚背包的做法。**

定义 $f_{u,j}$ 表示 $u$ 是 `dfs` 序中第 $j$ 个点，除了子树内的情况其他都考虑了的方案数。（~奇怪的定义~）

答案需要把子树内的贡献乘上，即 $ans_{i,j}=f_{i,j} \times g_i$，$g_i= pr_j \times \prod g_j(j \in son_u)$。也就是儿子数量的全排列方案乘上每个儿子的方案数。

考虑转移为：$f_{to,j}=f_{u,k}\times dp_{to,p,k} \times pr_p \times pr_{num-p-1} \times \frac{\prod g_{To}}{g_{to}} $，其中 $dp_{to,p,k}$ 表示在 $u$ 的子树中不选 $to$ 这个子树的情况下选择了 $p$ 个子树，大小为 $k$ 的方案数，然后这个式子显然可以优化到 $O(n^3)$，但是求 $dp_{to,p,k}$ 是 $O(n^4)$ 的。

不同于其他题解的回滚，不妨用一个小 trick 分治。假设当前的区间是 $[l,r]$，把 $[l,mid]$ 的儿子加入答案，继续分治 $[mid+1,r]$ 区间，然后清空数组，重新把 $[mid+1,r]$ 的儿子加入答案，分治 $[mid+1,r]$ 区间。不难想到当 $l=r$ 时，**整个区间只有 $l$ 这个儿子未加入答案了**，这样就完成了对 $dp_{to,p,k}$ 数组的求解。

时间复杂度 $O(n^3 \log n)$。 

```cpp
#include<bits/stdc++.h> 
#define int long long 
#define x first 
#define y second 
#define il inline 
#define em emplace 
#define eb emplace_back 
#define debug() puts("-----") 
using namespace std; 
typedef pair<int,int> pii; 
il int read(){ 
	int x=0,f=1; char ch=getchar(); 
	while(ch<'0'||ch>'9'){ if(ch=='-') f=-1; ch=getchar(); } 
	while(ch>='0'&&ch<='9') x=(x<<1)+(x<<3)+(ch^48),ch=getchar(); 
	return x*f; 
} 
const int N=502; 
const int mod=998244353; 
int n; 
int g[N]; 
int pr[N]; 
int siz[N]; 
int dpf[N]; 
int f[N][N]; 
int h[N],idx=0; 
vector<int> fg[N][N]; 
int dp[N][N],lst[N][N][10]; 
struct Edge{ 
	int to,ne; 
}e[N<<1]; 
il int qmi(int x,int k){ 
	int res=1; 
	while(k){ 
		if(k&1) res=res*x%mod; 
		x=x*x%mod; k>>=1; 
	} return res; 
} 
il void add(int u,int v){ 
	e[idx].to=v,e[idx].ne=h[u],h[u]=idx++; 
} 
il void dfsp(int u,int fa){ 
	g[u]=siz[u]=1; int num=0; 
	for(int i=h[u];i!=-1;i=e[i].ne){ 
		int to=e[i].to; 
		if(to==fa) continue; 
		dfsp(to,u); siz[u]+=siz[to]; 
		g[u]=g[u]*g[to]%mod; num++; 
	} g[u]=g[u]*pr[num]%mod; 
} 
int a[N]; 
int num=0,sz=0,res; 
il void calc(int l,int r,int dep){ 
	if(l==r){ 
		for(int p=0;p<num;p++){ 
			fg[a[l]][p].resize(sz+1); 
			for(int k=0;k<=sz;k++) fg[a[l]][p][k]=dp[p][k]; 
		} return ; 
	} int mid=l+r>>1; 
	for(int p=0;p<=num;p++) for(int k=0;k<=sz;k++) lst[p][k][dep]=dp[p][k]; 
	for(int i=l;i<=mid;i++){ 
		for(int p=num-1;p>=1;p--){ 
			for(int k=sz;k>=siz[a[i]];k--){ 
				dp[p][k]=(dp[p][k]+dp[p-1][k-siz[a[i]]])%mod; 
			} 
		} 
	} calc(mid+1,r,dep+1); 
	for(int p=0;p<=num;p++) for(int k=0;k<=sz;k++) dp[p][k]=lst[p][k][dep]; 
	for(int i=mid+1;i<=r;i++){ 
		for(int p=num-1;p>=1;p--){ 
			for(int k=sz;k>=siz[a[i]];k--){ 
				dp[p][k]=(dp[p][k]+dp[p-1][k-siz[a[i]]])%mod; 
			} 
		} 
	} calc(l,mid,dep+1); 
} 
il void init(int u,int fa){ 
	num=0,sz=siz[u]; 
	for(int i=h[u];i!=-1;i=e[i].ne) if(e[i].to!=fa) a[++num]=e[i].to; 
	if(!num) return ; 
	for(int p=0;p<num;p++) for(int k=0;k<=sz;k++) dp[p][k]=0; 
	dp[0][0]=lst[0][0][0]=1,calc(1,num,0); 
	for(int i=h[u];i!=-1;i=e[i].ne){ 
		int to=e[i].to; 
		if(to==fa) continue; 
		init(to,u); 
	} 
} 
il void dfs(int u,int fa){ 
	num=0,sz=siz[u],res=1; 
	for(int i=h[u];i!=-1;i=e[i].ne) if(e[i].to!=fa) res=res*g[e[i].to]%mod,num++; 
	for(int i=h[u];i!=-1;i=e[i].ne){ 
		int to=e[i].to,inres=res*qmi(g[to],mod-2)%mod; 
		if(to==fa) continue; 
		memset(dpf,0,sizeof dpf); 
		for(int p=0;p<num;p++){ 
			for(int k=0;k<sz;k++){ 
				dpf[k]=(dpf[k]+fg[to][p][k]*pr[p]%mod*pr[num-p-1]%mod*inres%mod)%mod; 
			} 
		} for(int k=1;k<=n;k++){ 
			for(int j=k+1;j<=n;j++){ 
				f[to][j]=(f[to][j]+f[u][k]*dpf[j-k-1]%mod)%mod; 
			} 
		} 
	} for(int i=h[u];i!=-1;i=e[i].ne){ 
		int to=e[i].to; 
		if(to==fa) continue; 
		dfs(to,u); 
	} 
} 
// f[to][j]=(f[to][j]+f[u][j-k-1]*fg[to][p][k]%mod*pr[p]%mod*pr[num-p-1]%mod*res%mod*inv[to]%mod)%mod; 
signed main(){ 
	memset(h,-1,sizeof h); 
	n=read(); f[1][1]=pr[0]=1;  
	for(int i=1,u,v;i<n;i++) u=read(),v=read(),add(u,v),add(v,u),pr[i]=pr[i-1]*i%mod; 
	dfsp(1,0),init(1,0),dfs(1,0); 
	for(int i=1;i<=n;i++){ 
		for(int j=1;j<=n;j++) printf("%lld ",f[i][j]*g[i]%mod); 
		puts(""); 
	} return 0; 
} 
```
