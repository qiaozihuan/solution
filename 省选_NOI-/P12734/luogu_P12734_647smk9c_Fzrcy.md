显然这是一道树形 DP。

设 $F_u$ 为不选择历史事件 $u$ 时将子树 $u$ 内所有需要回忆的历史事件全部回忆所需的时间，$f_{u,k}$ 表示历史事件 $u$ 已经被回忆且目前还可以再回忆 $k$ 个历史事件的情况下，将子树 $u$ 内所有需要回忆的历史事件全部回忆所需的时间。

先考虑 $F_u$ 的状态转移方程：若历史事件 $u$ 需要被回忆，则 $F_u=\infty$。否则有状态转移方程：

$$
F_u=\sum_{v\in son(u)}\min(F_v,f_{v,K-1}+r_v)
$$

再考虑 $f_{u,k}$ 的状态转移方程。

对于 $u$ 的儿子 $v$，有三种情况：

1. 单独回忆子树 $v$ 内的所有需要回忆的历史事件，此时的贡献为 $\min(F_v,f_{v,K-1}+r_v)$。
2. 回忆历史事件 $v$，不忘记历史事件 $u$，然后将子树 $v$ 内所有需要回忆的历史事件全部回忆。此时的贡献为 $f_{v,k-1}+t_v$。
3. 回忆历史事件 $v$，**忘记**历史事件 $u$，然后将子树 $v$ 内所有需要回忆的历史事件全部回忆。由于题目说明不会再次记起任何曾经忘记过的事件，所以这种情况只会出现一次。且要在其他儿子的子树内的所有需要回忆的历史事件均被回忆后才能回忆历史事件 $v$。

$f_{u,k}$ 的状态转移方程为：

$$
f_{i,k}=\min(\sum_{v\in son(u)}\min\{F_v,f_{v,K-1}+r_v,f_{v,k-1}+t_v\},\min_{v\in son(u)}\{f_{v,k}+t_v+\sum_{w\in son(u),w\not=v}\min\{F_w,f_{w,K-1}+r_w,f_{w,k-1}+t_w\}\})
$$

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long LL;
const LL Inf=1.9e17;
const int N=1e5+999;

int h[N],nt[N],to[N],cnt;
inline void lnk(int x,int y){
	nt[++cnt]=h[x],h[x]=cnt,to[cnt]=y;
}
int n,m,K,p[N],R[N],T[N];
LL f[N][12],F[N];
bool bo[N],O[N]; // bo：若子树 u 中存在需要回忆的事件，则为 true，用于剪枝，其实没啥用。
inline void dp(int u){
	if(!bo[u])return;
	for(int i=h[u];i;i=nt[i])dp(to[i]);
	memset(f[u],0,sizeof f[u]);F[u]=0;
	for(int i=h[u],v=to[h[u]];i;i=nt[i],v=to[i]){
		if(!bo[v])continue;
		F[u]+=min(F[v],f[v][K-1]+R[v]);
		for(int k=0;k<=K;k++)
			f[u][k]+=min((k?f[v][k-1]+T[v]:Inf),min(F[v],f[v][K-1]+R[v]));
	}
	for(int k=1;k<K;k++){
		LL tmp=f[u][k];
		for(int i=h[u],v=to[h[u]];i;i=nt[i],v=to[i]){
			if(!bo[v])continue;
			f[u][k]=min(f[u][k],tmp-min((k?f[v][k-1]+T[v]:Inf),min(F[v],f[v][K-1]+R[v]))+f[v][k]+T[v]);
		}
	}
	if(O[u])F[u]=Inf;
	for(int i=1;i<=K;i++)
		f[u][i]=min(f[u][i],f[u][i-1]);
}

int main(){
#ifdef LOCAL
	freopen("a.in","r",stdin);
	freopen("a.out","w",stdout);
#endif
	int tt;scanf("%d",&tt);
	while(tt--){
		scanf("%d%d%d",&n,&m,&K);
		cnt=0,memset(h,0,(n+3)<<2);
		memset(bo,0,n+3);memset(O,0,n+3);
		for(int i=1;i<=n;i++)scanf("%d",&p[i]),lnk(p[i],i);
		for(int i=1;i<=n;i++)scanf("%d",&R[i]);
		for(int i=1;i<=n;i++)scanf("%d",&T[i]);
		for(int i=1,x;i<=m;i++)scanf("%d",&x),O[x]=bo[x]=true;
		for(int i=n;i;i--)bo[p[i]]|=bo[i];
		dp(0);
		cout<<F[0]<<endl;
	}
	return 0;
}
```
