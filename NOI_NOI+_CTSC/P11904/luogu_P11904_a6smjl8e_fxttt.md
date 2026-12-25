好题，但大多题解讲的不清楚。

首先，想到 dp。转移显然有两种：
1. 在点 $u$ 使用一个代币 $f_u=\min f_v+1$。
2. 在点 $u$ 不使用代币，随机走 $f_u=\max f_v$。

直接 dp 后效性严重，但是观察到 $\max f_u\le n$ 且 $n$ 很小，支持 $O(nm)$ 做法，可以考虑从小到大枚举 $f_u$ 的值 $w$ 进行 dp。

具体地，先预处理出不能到终点的所有节点。

然后从 $0$ 到 $n$ 枚举 $w$。

对于每个 $w$，先找到每个 $f_v=w-1$ 的点 $v$，用 $w$ 更新所有能一步到达 $v$ 且 $f_u$ 未赋值的点 $u$，这相当于第一种转移。同时，因为 $w$ 从小到大枚举，所以满足转移中取最小值的条件（满足最优性）。

再从每个不能到终点的节点出发，在反图上跑 dfs 或 bfs，只经过并标记 $f_u$ 未赋值的点 $u$，跑完后用 $w$ 更新所有未标记且 $f_i$ 未赋值的点 $i$。这一步相当于第二种转移。

> 解释一下在干啥。考虑什么时候能用第二种转移，就是点 $u$ 能到的所有节点 $v$ 都能到终点的时候。具体的，点 $u$ 能用 $w$ 更新的条件是 $u$ 连向的所有点 $v$ 的 $f_v\le w$。因为 $w$ 从小到大枚举，所以 $f_v$ 只要被赋值了，就一定小于等于 $w$。同时，还是因为 $w$ 从小到大枚举，所以最优性和正确性显然。
 
本题难点在此，需要仔细思考。

最后，$f_s$ 即为答案，若 $f_s$ 未标记，则不可达。

好了，还有看不懂的就看代码吧。
```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
typedef unsigned long long ull;
vector<int> g[3010];
int vis1[3010];
int vis2[3010];
int f[3010];
void dfs1(int x,int fa){//预处理
	vis1[x]=1;
	for(int i=0;i<g[x].size();i++){
		int y=g[x][i];
		if(y==fa || vis1[y])	continue;
		dfs1(y,x);
	}
}
void dfs2(int x,int fa){//标记
	vis2[x]=1;
	for(int i=0;i<g[x].size();i++){
		int y=g[x][i];
		if(y==fa || vis2[y] || f[y]!=0x3f3f3f3f)	continue;
		dfs2(y,x);
	}
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	int n,m,st,ed;
	cin>>n>>m;
	for(int i=1;i<=m;i++){
		int x,y;
		cin>>x>>y;
		g[y].push_back(x);
	}
	cin>>st>>ed;
	dfs1(ed,ed);
	memset(f,0x3f,sizeof(f));
	f[ed]=0;
	for(int w=0;w<=n;w++){
		for(int x=1;x<=n;x++){
			if(f[x]!=w-1)	continue;
			for(int i=0;i<g[x].size();i++){
				int y=g[x][i];
				if(f[y]==0x3f3f3f3f){
					f[y]=w;//第一种转移
				}
			}
		}
		for(int i=1;i<=n;i++){
			vis2[i]=0;//记得每次清空标记
		}
		for(int i=1;i<=n;i++){
			if(vis1[i]==0){
				dfs2(i,i);
			}
		}
		for(int i=1;i<=n;i++){
			if(vis2[i]==0 && f[i]==0x3f3f3f3f){
				f[i]=w;//第二种转移
			}
		}
	}
	if(f[st]==0x3f3f3f3f){
		f[st]=-1;
	}
	cout<<f[st];
return 0;
}
```
