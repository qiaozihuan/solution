题解区做法不人类，给个人类做法。

考虑树形 dp，只设一个 $f_u$ 显然无法转移，仔细分析一下发现可以设 $f_{u,i}$ 表示因为其祖先失败而导致 $u$ 需要期望被走 $i$ 次的情况下，$u$ 子树内的最小期望，转移是：

$$f_{u,i}=c_up_ui+\min(a_u+\sum_v f_{v,p_u},\sum_v f_{v,p_ui})$$

发现 $i$ 这一维很大，但是根据 B1 的结论，答案最大是 $10^{32}$ 量级的（全部建存档点），那么很大的 $i$ 看上去就**没有用**了。

再分析，发现每个 $f_u$ 的合法 $i$ 是它从父亲开始到某个祖先的 $p$ 值之积，这个东西在保证不是很大的前提下只有 log 种取值。

于是直接把状态存下来可以做到单 log 的状态，然后直接转移就做完了。

这个做法我调了 3h，有以下细节问题：

- 上面说的“很大的 $i$ 看上去就**没有用**了”并不是完全对的，事实上因为 $c$ 可能是 $0$，所以很大的 $i$ 也可能有 dp 值，但是此时我们不关心它具体的值，于是直接用 inf 代替即可。

- dp 值等需要使用 int128 存储最后再取模，中间有若干运算可能爆 int128，需要进行一些处理。

- 使用 map 等储存状态可能导致 TLE/MLE，可以直接对于每个 $u$ 使用数组存储可能的 $i$ 取值，转移时 $p_u$ 和 $p_u i$ 的位置可以 $O(1)$ 在其中推出。

总时间复杂度 $O(n\log n+n\log V)$，可以通过。

```cpp
#include<bits/stdc++.h>
#define N 100005
#define int long long
#define i128 __int128
using namespace std;
const int mod=998244353;
int sub,T,n,a[N],c[N],p[N];
i128 inf=1e36,lim=1e33;
vector<int>e[N];
i128 val[N][115],f[N][115],tmp[115];
int len[N];
void dfs(int u,int fa){
	for(int i=1;i<=len[u];++i)tmp[i]=val[u][i];
	int L=len[u];
	if(p[u]!=1){
		while(tmp[L]>=lim/p[u]||tmp[L]*p[u]>=lim)--L;
		for(int i=1;i<=L;++i)tmp[i]*=p[u];
	}
	if(tmp[1]!=p[u]){
		for(int i=L;i>=1;--i)tmp[i+1]=tmp[i];
		tmp[1]=p[u];++L; 
	}
	int son=0;
	for(int k=0;k<e[u].size();++k){
		int v=e[u][k];
		if(v==fa)continue;
		len[v]=L;
		for(int i=1;i<=L;++i)val[v][i]=tmp[i];
	}
	for(int k=0;k<e[u].size();++k){
		int v=e[u][k];
		if(v==fa)continue;
		dfs(v,u);son=1;
	} 
	val[u][++len[u]]=lim;
	for(int j=1;j<=len[u];++j){
		i128 i=val[u][j];
		i128 s1=0,s2=0;
		for(int k=0;k<e[u].size();++k){
			int v=e[u][k];
			if(v==fa)continue;
			int pos1=1;
			int pos2;
			if(val[u][1]!=1)pos2=min(j+1,len[v]);
			else pos2=min(j,len[v]);
			s1=min(s1+f[v][pos1],inf);
			s2=min(s2+f[v][pos2],inf);
		}
		i128 df;
		if(c[u]*p[u]>inf/i)df=inf;
		else if(!son)df=c[u]*p[u]*i;
		else df=min(a[u]+s1,s2)+c[u]*p[u]*i;
		f[u][j]=df;
	}
}
signed main(){
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin>>sub>>T;
	while(T--){
		cin>>n;
		for(int i=0;i<=n;++i)e[i].clear();
		for(int i=1;i<=n;++i)len[i]=0;
		for(int i=1;i<n;++i){
			int u,v;cin>>u>>v;
			e[u].push_back(v);e[v].push_back(u);
		}
		for(int i=1;i<=n;++i)cin>>a[i]>>c[i]>>p[i];
		val[1][1]=1;len[1]=1;
		dfs(1,0);
		cout<<(int)(f[1][1]%mod)<<'\n';
	}
	return 0;
}

```
