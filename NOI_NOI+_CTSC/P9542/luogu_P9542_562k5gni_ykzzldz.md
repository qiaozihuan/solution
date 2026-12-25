根据部分分，先考虑特殊情况。

- 图是一个环：

  - 奇环：棋子可以随便移动，答案为黑色棋子数乘白色棋子数乘最大边权。

  - 偶环：对环进行奇偶染色，发现每个棋子都能走到与其奇偶性相同的结点上，于是最优策略一定是将棋子移向最大边权的两个端点。
 
  - 我们可以发现，若给定的图中有环，则可以将所有棋子通过操作都放到环上。这种情况我们在下面讨论。

- 图是一棵树：

  - 图不是一条链：那么图中一定有一个度数至少为三的点，令这个点为树的根。我们可以先经过一次操作，使得至少有一个叶子结点为空。操作这个结点，可以使根节点的其他子树中的棋子往根节点走，使这棵子树中的棋子往叶子结点走。容易发现，两个棋子间的奇偶性仍然不变，于是可以套用偶环的结论，对树进行奇偶染色，将棋子移向最大边权的两个端点。

  - 图是一条链：这里是本题最难的部分。一个状态是合法的，当且仅当两个棋子间的奇偶性不变且初始位置相邻的棋子距离不增。考虑 dp，设 $f_{i,l,r}$ 表示考虑到 $i$ 这个位置，$i$ 这个位置放了编号为 $[l,r]$ 之间的棋子所产生的最大答案。记 $num([l_1,r_1],[l_2,r_2])$ 表示两个区间的配对个数，$dis(x,y)$ 表示编号为 $x$ 和 $y$ 的棋子初始的距离，转移分为两种情况：

    1. 从 $i-1$ 转移过来，会产生贡献，$f_{i,l,r}=\max f_{i-1,l',l-1}+num([l,r],[l',l-1])\times w(i-1,i)$，需要保证 $dis(l-1,l)$ 为奇数，单次转移复杂度 $O(n)$。
    2. 从前面转移过来，不产生贡献，$f_{i,l,r}=\max_{j=i-dis(l-1,l)}^{i-1} f_{j,l',l-1}$，需要保证 $i-j$ 与 $dis(l-1,l)$ 的奇偶性相同。仔细分析一下，这个地方是均摊 $O(n)$ 的，总复杂度 $O(n^4)$，可以通过。

到这里已经获得了 $20$ 分，但是你会发现，这篇题解已经快结束了。

对于整个题目，我们先将链的情况特判出来。如果图中存在奇环，则可以任意改变两个棋子间的奇偶性，答案为黑色棋子数乘白色棋子数乘最大边权。对于其他情况（图中有偶环或是不为链的树），可以将所有棋子放在最大边权的两个端点，答案是好计算的。总复杂度为 $O(n^4)$。下面给出代码：

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=1e4,M=110;
struct node{
	int x,c;
}a[N];
struct edge{
	int v,w;
};
vector<edge>e[N];
int n,m,k,jl[N],in[N],mxin,mxw,col[N],rt=1,dfn[N],id[N],cnt,fl,ok[M][M],sum[M][M][2],ans,f[M][M][M];
void dfs(int u){
	dfn[u]=++cnt;
	id[cnt]=u;
	for(int i=0;i<e[u].size();i++){
		int v=e[u][i].v;
		if(col[v]){
			if(col[u]==col[v])fl=1;
			continue;
		}
		col[v]=3-col[u];
		dfs(v);
	}
}
bool cmp(node a,node b){
	return dfn[a.x]<dfn[b.x];
}
signed main(){
	cin>>n>>m>>k;
	for(int i=1;i<=n;i++){
		jl[i]=-1;
	}
	for(int i=1;i<=k;i++){
		cin>>a[i].x>>a[i].c;
		jl[a[i].x]=a[i].c;
	}
	for(int i=1;i<=m;i++){
		int u,v,w;
		cin>>u>>v>>w;
		e[u].push_back({v,w});
		e[v].push_back({u,w});
		in[u]++,in[v]++;
		mxin=max(mxin,max(in[u],in[v]));
		mxw=max(mxw,w);
	}
	for(int i=2;i<=n;i++){
		if(in[i]<in[rt])rt=i;
	}
	col[rt]=1;
	dfs(rt);
	if(m==n-1&&mxin==2){
		sort(a+1,a+1+k,cmp);
		memset(f,128,sizeof f);
		for(int i=1;i<=k;i++){
			ok[i][i]=1;
			for(int j=i+1;j<=k;j++){
				if((dfn[a[j].x]-dfn[a[j-1].x])%2)break;
				ok[i][j]=1;
			}
		}
		for(int i=1;i<=k;i++){
			for(int j=i;j<=k;j++){
				sum[i][j][0]=sum[i][j-1][0];
				sum[i][j][1]=sum[i][j-1][1];
				sum[i][j][a[j].c]++;
			}
		}
		f[0][0][0]=0;
		for(int i=1;i<=n;i++){
			for(int l=1;l<=k;l++){
				int dis=dfn[a[l].x]-dfn[a[l-1].x];
				for(int r=l;r<=k;r++){
					if(!ok[l][r])break;
					if(l==1)f[i][l][r]=0;
					int w=0;
					for(int j=0;j<e[id[i]].size();j++){
						int v=e[id[i]][j].v;
						if(v==id[i-1])w=e[id[i]][j].w;
					}
					if(dis%2){
						for(int L=0;L<l;L++){
							f[i][l][r]=max(f[i][l][r],f[i-1][L][l-1]+(sum[L][l-1][0]*sum[l][r][1]+sum[L][l-1][1]*sum[l][r][0])*w);
						}
					}
					for(int j=max(1ll,i-dis);j<i;j++){
						if((i-j)%2!=dis%2)continue;
						for(int L=0;L<l;L++){
							f[i][l][r]=max(f[i][l][r],f[j][L][l-1]);
						}
					}
					if(r==k)ans=max(ans,f[i][l][r]);
				}
			}
		}
		cout<<ans;
	}
	else{
		if(!fl){
			int cnt0=0,cnt1=0,cnt2=0,cnt3=0;
			for(int i=1;i<=n;i++){
				if(col[i]==1){
					if(jl[i]==0)cnt0++;
					if(jl[i]==1)cnt1++;
				}
				else{
					if(jl[i]==0)cnt2++;
					if(jl[i]==1)cnt3++;
				}
			}
			cout<<mxw*(cnt0*cnt3+cnt1*cnt2);
		}
		else{
			int cnt0=0,cnt1=0;
			for(int i=1;i<=n;i++){
				if(jl[i]==0)cnt0++;
				if(jl[i]==1)cnt1++;
			}
			cout<<mxw*cnt0*cnt1;
		}
	}
	return 0;
}
```
