### 前置知识：
- 对于一棵树的一个节点 $u$，当点 $v$ 到点 $u$ 的距离比点 $u$ 到其他点的距离都要大，那么点 $v$ 是这棵树上的直径中的一段。

### 思路：
1. 能对点 $u$ 产生贡献的点，一定在关于点 $u$ 的最长链上。

2. 对于直径的两端各算一次答案，取其最大值为答案。

3. 在遍历这棵树时，用一个栈来记录所有可能产生贡献的点，用一个桶来记录答案。

4. 处理到一个点时，先遍历重儿子，把栈中和其距离小于等于深度最大的轻儿子弹出栈，即清除不产生贡献的点。

5. 再遍历所有轻儿子，把栈中和其距离小于等于重儿子的点弹出栈。

6. 时间复杂度 $\mathcal O(n)$。

### 代码：
```cpp
#include <bits/stdc++.h>
using namespace std;
const int N=2e5+10;
int n,m,x,y,val[N],rt=1,dep[N],son[N][2],f[N],ans[N];
int t[N],cnt=0,in[N],tot=0;
vector<int>g[N];
void ins(int x){
	cnt+=!t[x]++;
}
void del(int x){
	cnt-=!--t[x];
}
void dfs1(int u,int fa){
	dep[u]=dep[fa]+1;
	if(dep[u]>dep[rt])rt=u;
	for(int i=0;i<g[u].size();i++){
		int v=g[u][i];
		if(v==fa)continue;
		dfs1(v,u);
	}
}
void dfs2(int u,int fa){
	dep[u]=dep[fa]+1;
	son[u][0]=son[u][1]=0;
	for(int i=0;i<g[u].size();i++){
		int v=g[u][i];
		if(v==fa)continue;
		dfs2(v,u);
		if(f[v]>f[son[u][0]]){
			son[u][1]=son[u][0];
			son[u][0]=v;
		}else if(f[v]>f[son[u][1]]){
			son[u][1]=v;
		}
	}
	f[u]=f[son[u][0]]+1;
}
void dfs3(int u,int fa){
	if(fa){
		ins(val[fa]);
		in[++tot]=fa;
	}
	if(son[u][0]){
		while(tot&&dep[in[tot]]>=dep[u]-f[son[u][1]]){
			del(val[in[tot--]]);
		}
		dfs3(son[u][0],u);
	}
	while(tot&&dep[in[tot]]>=dep[u]-f[son[u][0]]){
		del(val[in[tot--]]);
	}
	for(int i=0;i<g[u].size();i++){
		int v=g[u][i];
		if(v==fa||v==son[u][0])continue;
		dfs3(v,u);
	}
	ans[u]=max(ans[u],cnt);
	if(in[tot]==fa)del(val[in[tot--]]);
}
void solve(int u){
	rt=u;
	dfs1(u,0);
	dfs2(rt,0);
	memset(t,0,sizeof(t));
	tot=cnt=0;
	dfs3(rt,0);
}
int main(){
	cin >>n>>m;
	for(int i=1;i<n;i++){
		cin >>x>>y;
		g[x].push_back(y);
		g[y].push_back(x);
	}
	for(int i=1;i<=n;i++){
		cin >>val[i];
	}
	solve(rt);solve(rt);
	for(int i=1;i<=n;i++){
		cout <<ans[i]<<endl;
	}
	return 0;
}

```
