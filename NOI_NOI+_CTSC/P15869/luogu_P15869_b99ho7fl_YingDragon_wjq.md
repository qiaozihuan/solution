考虑每个顶点 $v$，其度数为 $d_v$。在欧拉回路中，进入 $v$ 的边与离开 $v$ 的边必然两两配对，每一对代表一次“经过”该顶点。为了避免回头路，每一对中的两条边必须分别连接不同的邻居。因此，问题转化为：对每个顶点，将其所有邻接边（按照邻居分组）两两配对，使得配对的两条边来自不同的邻居组。

容易想到，对于一个顶点，如果某个邻居的边数超过了 $\frac{d_v}{2}$，那么无论如何配对，必有至少两条来自该邻居的边配成一对，从而产生非法形状。因此，这是无解的条件。反过来，只要所有邻居的边数都不超过 $\frac{d_v}{2}$，就可以先排序，然后把序列分成前后两份，进行配对。显然，这种方式总能保证配对成功。

所以整个判定条件就是：图连通，所有点度数为偶数，且每个点的每个邻居的边数不超过该点度数的一半。这两个条件显然是充分的，因为配对后，我们将每个顶点处的“进入-离开”关系固定下来，整个图的所有边就变成了若干条“有向环”的并，而原图的连通性保证了这些环可以首尾相接合并成一条欧拉回路，且合并过程不会破坏已配对的约束。

构造方法如下：先对每个顶点执行配对，用数组 $p_i$ 记录编号为 $i$ 的边在某个端点处配对的边。具体地，由于我们成对加边，每条无向边对应两条有向边，配对时直接记录从某个有向边到另一个有向边的跳转。然后从任意顶点出发，沿着配对边行走：每次到达一个顶点，根据进入该顶点的有向边，找到配对边作为下一步离开的边，并标记已访问。由于配对保证不走回头路，且最终所有边被访问一次，行走路径就是合法的序列。最后将行走过程中经过的顶点顺序输出。

时间复杂度为 $O(m\log m)$，主要来自对每个顶点的邻接边按邻居编号排序以便分组。空间复杂度 $O(n+m)$。

细节详见代码：

```cpp
#include<bits/stdc++.h>
#define N 1000005
//#define int long long
#define endl '\n'
using namespace std;

int c,t,n,m,du[N],p[N<<1],now[N];
bool vis[N<<1];
struct edge{
	int v,i;
};
struct edge2{
	int u,v;
}bian[N<<1];
vector<edge> e[N];
unordered_map<int,int> ma;
stack<int> stk;

bool cmp(edge a,edge b){
	return a.v<b.v;
}
inline void dfs(int u,int pre){
//	printf("tiaoshi:%d %d %d\n",u,pre,fa);
//	for(int i=2;i<=2*m+1;i++){
//		printf("%d:%d\n",i,vis[i]);
//	}
//	puts("");
	if(pre!=-1){
		int idx=p[pre],v=bian[idx].v;
		if(!vis[idx]&&bian[pre].u!=v){
			vis[idx]=vis[idx^1]=1;
			dfs(v,idx);
		}
	}
	int len=e[u].size();
	for(int i=0;i<len;i++){
		edge ed=e[u][i];
		int v=ed.v,idx=ed.i;
		if(!vis[idx]&&bian[pre].u!=v){
			vis[idx]=vis[idx^1]=1;
			dfs(v,idx);
		}
	}
	stk.push(u);
}

signed main()
{
//	freopen(".in","r",stdin);
//	freopen(".out","w",stdout);
	scanf("%d%d",&c,&t);
	while(t--){
		scanf("%d%d",&n,&m);
		for(int i=1;i<=n;i++){
			e[i].clear();
		}
		memset(vis,0,sizeof(vis));
		memset(du,0,sizeof(du));
		memset(now,0,sizeof(now));
		for(int i=1;i<=m;i++){
			int u,v;
			scanf("%d%d",&u,&v);
			e[u].push_back(edge{v,i<<1});
			e[v].push_back(edge{u,i<<1|1});
			bian[i<<1]=edge2{u,v};
			bian[i<<1|1]=edge2{v,u};
			du[u]++;
			du[v]++;
		}
		bool flag=0;
		for(int i=1;i<=n;i++){
			if(du[i]&1){
				printf("-1\n");
				flag=1;
				break;
			}
			ma.clear();
			for(edge ed:e[i]){
				int v=ed.v;
				ma[v]++;
				if(ma[v]>e[i].size()/2){
					printf("-1\n");
					flag=1;
					break;
				}
			}
			if(flag) break;
		}
		if(flag) continue;
		for(int i=1;i<=n;i++){
			sort(e[i].begin(),e[i].end(),cmp);
			for(int j=0;j<e[i].size()/2;j++){
				p[e[i][j].i^1]=e[i][j+e[i].size()/2].i;
				p[e[i][j+e[i].size()/2].i^1]=e[i][j].i;
			}
		}
//		printf("12220915\n");
		dfs(1,-1);
		while(stk.size()){
			printf("%d ",stk.top());
			stk.pop();
		}
		puts("");
	}
	return 0;
}
```
