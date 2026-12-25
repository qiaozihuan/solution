## 1. Description

JOI 国有 $N$ 个城镇，城镇编号为 $1$ 到 $N$。这些城镇之间有 $N-1$ 条道路，编号为 $1$ 到 $N-1$。道路 $i$ ($1 \le i \le N-1$) 双向连接城镇 $P_i$ ($P_i \le i$) 和城镇 $i+1$。保证从城镇 $1$ 出发，可以通过若干条道路到达任意城镇。

此外，JOI 国有 $N-1$ 条与道路平行的河流，河流编号为 $1$ 到 $N-1$。河流 $i$ ($1 \le i \le N-1$) 与道路 $i$ 平行，从城镇 $P_i$ 流向城镇 $i+1$。

$N$ 个城镇中各放置了一盏灯。每盏灯都有一个强度。当城镇 $t$ ($1 \le t \le N$) 处的灯强度为 $l$ 时，从该城镇出发，经过少于 $l$ 条道路可以到达的城镇都会被这盏灯照亮。初始时，所有灯的强度均为 $0$，没有任何城镇被照亮。

你可以进行任意次（包括 $0$ 次）顺流而下。每次顺流而下从位于城镇 $1$ 的状态开始，首先将城镇 $1$ 处的灯强度增加 $1$。然后，依次重复以下操作：

1. 决定是否结束本次顺流而下。但如果当前所在城镇没有流出的河流，则必须结束。
2. 若继续顺流而下，则从当前城镇流出的河流中选择一条，沿着该河流移动。移动后，将到达的城镇处的灯强度增加 $1$。

若在城镇 $t$ 结束本次顺流而下，则此次顺流而下产生的成本为 $C_t$。你希望通过进行若干次顺流而下，使得每个城镇都至少被一盏灯照亮。在此基础上，需要最小化顺流而下产生的总成本。

## 2. Solution

首先发现贪心没有前途，考虑 dp。\
对于一个点 $u$，他的作用仅限于子树内，原因在于，$l_{fa_u}\ge l_u$，显然对于子树外的点，$fa_u$ 优于 $u$。\
换句话说，每一个点 $v$，一定只会被他的祖先点亮，所以，定义 $f_{u,i,j}$ 表示有 $i$ 次漂流在 $u$ 的子树内结束，且 $u$ 的子树内没有被点亮的点距离 $u$ 最远为 $j-1$ 的最小代价，特别的 $f_{u,i,0}$ 表示有 $i$ 次漂流在 $u$ 的子树内结束，且 $u$ 的子树被完全点亮的最小代价。\
初始值显然：$f_{u,i,j}=\begin{cases}0\ \ (i=0\wedge j=1)\\+\infty\ \ \text{otherwise} \end{cases}$。\
则转移平凡：$f^\prime_{u,i_1+i_2,\max(j_1,j_2+1)}\leftarrow f_{u,i_1,j_1}+f_{v,i_2,j_2}$，最后，$f_{u,i,0}=f_{u,j,i}+\max(0,i-j)mi_u$，其中 $mi_u=\min_{x\in subtree(u)} c_x$。\
暴力转移时间复杂度是 $O(n^4)$ 的，无法通过。\
考虑修改 $f_{u,i,j}$ 的定义为：有 $i$ 次漂流在 $u$ 的子树内结束，且 $u$ 的子树内没有被点亮的点距离 $u$ 最远不超过 $j-1$ 的最小代价。
此时转移变为：$f^\prime_{u,i_1+i_2,j}\leftarrow f_{u,i_1,j}+f_{v,i_2,j-1}$，最后，$f_{u,i,0}=f_{u,j,i}+\max(0,i-j)mi_u$，其中 $mi_u=\min_{x\in subtree(u)} c_x$。\
此时时间复杂度为 $O(n^3)$。\
注意，如果直接开三维的数组，空间复杂度无法接受，所以，需要动态开数组。

## 3. Code

```c++
/*by ChenMuJiu*/
/*略去缺省源与快读快写*/
const int N=705;
const ll inf=0x3F3F3F3F3F3F3F3F;
int n;
int fa[N],c[N],siz[N];
ll tmp[N][N];
vector<int>e[N];
vector<vector<ll>> dfs(int u){
	vector<vector<ll>> f=vector<vector<ll>>(siz[u]+5,vector<ll>(siz[u]+5,inf));
	vector<vector<ll>> fv;
	for(int i=1;i<=siz[u];i++)
		f[0][i]=0;
	f[0][0]=inf;

	int _siz=1;
	for(int v:e[u]){
		fv=dfs(v);
		for(int j=1;j<=_siz+siz[v];j++)
			for(int i1=0;i1<=_siz;i1++)
				for(int i2=0;i2<=siz[v];i2++){
					if(j-1>siz[v]){
						if(i2==0)tomin(tmp[i1][j],f[i1][j]);
					}else{
						tomin(tmp[i1+i2][j],f[i1][j]+fv[i2][j-1]);
					}
				}
				
		_siz+=siz[v];
		for(int i=0;i<=_siz;i++)
			for(int j=1;j<=_siz;j++)
				f[i][j]=tmp[i][j],tmp[i][j]=inf;
	}
	for(int i=1;i<=siz[u];i++)
		for(int j=0;j<=siz[u];j++)
			tomin(f[i][0],f[j][i]+1ll*max(0,i-j)*c[u]);
	
	for(int i=1;i<=siz[u];i++)
		for(int j=1;j<=siz[u];j++)
			tomin(f[i][j],f[i][j-1]);
	return f;
}
signed main(){
	read(n);
	for(int i=2;i<=n;i++){
		read(fa[i]);
		e[fa[i]].push_back(i);
	}
	for(int i=1;i<=n;i++)
		read(c[i]);
	
	for(int i=n;i>=2;i--){
		siz[i]++;
		siz[fa[i]]+=siz[i];
		tomin(c[fa[i]],c[i]);
	}
	siz[1]++;

	memset(tmp,0x3f,sizeof(tmp));
	vector<vector<ll>> f=dfs(1);
	
	ll ans=inf;
	for(int i=1;i<=n;i++)
		tomin(ans,f[i][0]);
	write(ans),Nxt;
}
```
