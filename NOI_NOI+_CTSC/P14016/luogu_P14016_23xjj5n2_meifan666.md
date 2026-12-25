科技啊，$O(n^2)$ 预处理，$O(1)$ 求出任意 $x$ 在树上拓扑序的排名 $k$ 的方案数。有用到什么程度？会了这题你就能多一道[集训队互测题](https://www.luogu.com.cn/problem/P10013)。

考虑 dp。我们设 $f_{u,i}$ 表示不考虑 $u$ 子树内除 $u$ 外的其他点，$u$ 的排名为 $i$ 的方案数（显然这里 $u$ 的子孙并不影响 $u$ 的排名），dp 时自上而下转移。

转移时枚举 $u$ 的儿子 $v$，显然从 $f_{u,i}$ 转移到 $f_{v,j}$ 时要考虑 $v$ 的兄弟的子树的贡献，即要多考虑 $siz_u-siz_v-1$ 个点。我们是从 $f_{u,i}$ 转移来的，所以必有 $i$ 个点在这些额外点前面。注意，$f_{v,j}$ 表示的是不考虑 $v$ 的子树内的点的，所以只要我们放好了额外点，那么 $v$ 的位置是固定的，且这 $siz_u-siz_v-1$ 个点只能放 $n-siz_v-1$ 个空，故这里的系数为 $\dbinom{n-siz_v-i}{siz_u-siz_v-1}$。这些额外点内部也要计数一下，也就是这些额外点的拓扑序，系数为 $\frac{(siz_u-siz_v-1)!}{\prod\limits_{x\in T(u)-T(v)-{u}}siz_x}$。所以，总的转移式为
$$f_{v,j}=\sum\limits_{i=1}^{j-1}f_{u,i}\times\dbinom{n-siz_v-i}{siz_u-siz_v-1}\times\frac{(siz_u-siz_v-1)!}{\prod\limits_{x\in T(u)-T(v)-{u}}siz_x}$$
你发现，$j$ 只会约束转移的上界，所以显然能用前缀和优化，于是有个 $O(n^2)$ 预处理的 dp。

注意了，这并不是最终答案，因为我们至今还没讨论 $u$ 子树的点对答案的影响。我们设最后要求的排名为 $k$，则这剩余的 $siz_u-1$ 个点能且仅能放在后 $n-k$ 个点，即 $\dbinom{n-k}{siz_u-1}$。这些点同样可以内部重排，方案数为 $\frac{siz_u!}{\prod\limits_{x\in T(u)}siz_x}$。整理一下，答案为
$$f_{u,k}\times\dbinom{n-k}{siz_u-1}\times\frac{siz_u!}{\prod\limits_{x\in T(u)}siz_x}$$
于是你有了 $O(1)$ 输出答案。

贴代码。
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=5010,mod=998244353;
int n,f[N][N],siz[N],jc[N],inv[N],jcinv[N],tmp[N],g[N];
vector<int>p[N];
int C(int x,int y){
	if(x<0||y<0||x<y)return 0;
	return jc[x]*jcinv[x-y]%mod*jcinv[y]%mod;
}
int ksm(int x,int k){
	int ans=1;
	while(k){
		if(k&1)ans=ans*x%mod;
		x=x*x%mod,k>>=1;
	}
	return ans;
}
void add(int &x,int y){x+=y,(x>=mod)&&(x-=mod);}
void dfs1(int x){
	siz[x]=1,g[x]=1;
	for(int y:p[x])dfs1(y),siz[x]+=siz[y],g[x]=g[x]*g[y]%mod;
	g[x]=g[x]*inv[siz[x]]%mod;
}
void dfs2(int x){
	for(int y:p[x]){
		int Inv=g[x]*ksm(g[y],mod-2)%mod;
		for(int i=1;i<=n;i++)tmp[i]=f[x][i]*C(n-siz[y]-i,siz[x]-siz[y]-1)%mod*jc[siz[x]-siz[y]-1]%mod*Inv%mod*siz[x]%mod;
		for(int i=1;i<=n;i++)add(tmp[i],tmp[i-1]);
		for(int i=1;i<=n;i++)f[y][i]=tmp[i-1];
		dfs2(y);
	}
}
signed main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	jc[0]=jcinv[0]=jc[1]=jcinv[1]=inv[1]=1;
	for(int i=2;i<N;i++)jc[i]=jc[i-1]*i%mod,inv[i]=(mod-mod/i)*inv[mod%i]%mod;
	for(int i=2;i<N;i++)jcinv[i]=jcinv[i-1]*inv[i]%mod;
	cin>>n;
	for(int i=2,fa;i<=n;i++)cin>>fa,p[fa].push_back(i);
	dfs1(1),f[1][1]=1,dfs2(1);
	for(int i=1;i<=n;i++)cout<<f[i][i]*C(n-i,siz[i]-1)%mod*jc[siz[i]]%mod*g[i]%mod<<' ';
	return 0;
}
```
