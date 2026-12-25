简单 dp 题调了 inf 年，不难想但挺有细节的一题。

首先肯定先一遍 dfs 求出所有重儿子的最小值，然后判断点能否成为重心，对于重心的数量分类讨论。

- 两个重心

在保留这两个点的基础上，分别在他们的子树中选取相同的点数，此时这两个点仍为重心。

设 $f_{u,i}$ 表示 在 $u$ 的子树中（包含 $u$）取 $i$ 个点的方案数，转移类似树上背包，有

$$ f_{u,1} \gets 1 $$
$$ f_{u,i} \gets f_{u,i-j} \times f_{v,j} $$

需要注意的是外层枚举选取点数 $i$ 时应倒序枚举。

设两个重心分别为 $rt1$，$rt2$，统计答案时枚举选出的点数 $i$，有

$$ ans \gets f_{rt1,i} \times f_{rt2,i} $$

- 一个重心

设重心为 $rt$。先以 $rt$ 为根跑一遍以上的 dfs 求出 $f$ 数组，$g_{i,j}$ 表示以 $rt$ 为根的子树中，选择了 $i$ 个点（包含 $rt$），$rt$ 的重儿子大小为 $j$ 时的方案数，转移仍然是一个背包状物，枚举总共选了 $i$ 个点，此前的重儿子为 $j$，当前子树 $v$ 中选了 $k$ 个点，有

$$ g_{1,0} \gets 1 $$
$$ g_{i,\max(j,k)} \gets g_{i-k,j} \times f_{v,k} $$

答案为

$$ \sum_{i=1}^n \sum_{j=0}^n \left[j \times 2<i\right] g_{i,j}$$

此外，所有转移中的循环边界 $size$ 都是可以随着新子树的加入而动态修改的，会比先求出总 $size$ 后 dp 要优。

时间复杂度 $O(n^3)$。


```cpp
bool M1;
#include<bits/stdc++.h>
#define look_memory cerr<<abs(&M2-&M1)/1024.0/1024<<'\n'
//#define int long long
//#define double long double
#define ll long long
#define db double
#define pb push_back
#define pii pair<int,int>
#define mkp make_pair
#define fr first
#define sc second
using namespace std;
template<typename T> void ckmin(T &x,T y){x=min(x,y);}
template<typename T> void ckmax(T &x,T y){x=max(x,y);}
const int N=205;
const int inf=1e9;
const int mod=10007;
int n;
int cnte,to[N<<1],nxt[N<<1],head[N];
inline void add(int u,int v){
	to[++cnte]=v;
	nxt[cnte]=head[u];
	head[u]=cnte;
}
int siz[N],mx[N],h;
void dfs(int u,int fa){
	siz[u]=1,mx[u]=0;
	for(int i=head[u];i;i=nxt[i]){
		int v=to[i];
		if(v==fa) continue;
		dfs(v,u);
		siz[u]+=siz[v];
		ckmax(mx[u],siz[v]);
	}
	ckmax(mx[u],n-siz[u]);
	ckmin(h,mx[u]);
}
int f[N][N],g[N][N];
void dfs1(int u,int fa){
	siz[u]=1;
	f[u][1]=1;
	for(int i=head[u];i;i=nxt[i]){
		int v=to[i];
		if(v==fa) continue;
		dfs1(v,u);
		siz[u]+=siz[v];
		for(int j=siz[u];j>=1;j--){
			for(int k=1;k<=siz[v];k++){
				f[u][j]=(f[u][j]+f[u][j-k]*f[v][k]%mod)%mod;
			}
		}
	}
}
void sol(int T){
	cin>>n;
	for(int i=1;i<=n;i++) head[i]=0;cnte=0;
	for(int i=0;i<=n;i++) for(int j=0;j<=n;j++) f[i][j]=g[i][j]=0;
	for(int i=1;i<n;i++){
		int u,v;cin>>u>>v;
		add(u,v),add(v,u);
	}
	h=inf;
	dfs(1,0);
	int cntrt=0;
	for(int i=1;i<=n;i++) cntrt+=(mx[i]==h);
	if(cntrt==1){
		int rt;
		for(int i=1;i<=n;i++) if(mx[i]==h) rt=i;
		dfs1(rt,0);
		g[1][0]=1;
		int sz=1,mxs=0;;
		for(int i0=head[rt];i0;i0=nxt[i0]){
			int v=to[i0];
			sz+=siz[v];
			for(int i=sz;i>=0;i--){
				for(int j=sz;j>=0;j--){
					for(int k=1;k<=siz[v];k++){
						if(i-k>=1) g[i][max(j,k)]=(g[i][max(j,k)]+g[i-k][j]*f[v][k]%mod)%mod;
					}
				}
			}
		}
		int ans=0;
		for(int i=1;i<=n;i++)
			for(int j=0;j*2<i;j++)
				ans=(ans+g[i][j])%mod;
		cout<<"Case "<<T<<": "<<ans<<"\n"; 
	}else{
		int rt1=0,rt2=0;
		for(int i=1;i<=n;i++){
			if(mx[i]==h){
				if(!rt1) rt1=i;
				else rt2=i;
			}
		}
		dfs1(rt1,rt2),dfs1(rt2,rt1);
		int ans=0;
		for(int i=1;i<=min(siz[rt1],siz[rt2]);i++){
			ans=(ans+f[rt1][i]*f[rt2][i]%mod)%mod;
		}
		cout<<"Case "<<T<<": "<<ans<<"\n"; 
	}
}
bool M2;
signed main(){
//	look_memory;
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	int T;cin>>T;
	for(int i=1;i<=T;i++) sol(i);
	return 0;
}
```
