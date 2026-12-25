[题目传送门](https://www.luogu.com.cn/problem/P5039)

## 题意 
- 选中一条边，将除此变之外的边都减一。
- 多少次以上操作可以使得编号为 $Lab$ 的边一定出现在该图的最小生成树上。

## 题解
~~首先，把其他边减一就等于把此边加一。~~

我们思考 kruskal 算法的原理：按边的边权从小到大排序，依次判断：若边的两个端点中至少有一个点没被选中，就把这条边加到最小生成树上。也就是说，如果我们想编号为 $Lab$ 被加入最小生成树，则**边权小于或等于 $d_{Lab}$ 的边不能联通 $x_{Lab}$ 和 $y_{Lab}$，否则此边就不能保证一定在最小生成树中**。也就是说，若有若干条边权小于 $d_{Lab}$ 的边能联通 $x_{Lab}$ 和 $y_{Lab}$，我们必须割掉其中的一条边。

怎么割掉一条边呢？显然，只要将此边的边权加到**严格大于** $d_{Lab}$，就相当于割掉了这条边。这不就是最小割模型吗！我们以 $d_i-d_{Lab}+1$ 为最大流量，跑一遍最小割及为答案。

## 代码
```cpp
#include <bits/stdc++.h>

#define F(i, j, k) for(int i=(j), ENDD=(k); i<=ENDD; ++i)
#define R(i, j, k) for(int i=(j), ENDD=(k); i>=ENDD; --i)

using namespace std;

const int N=2e4+7, M=2e5+7, INF=2e9;

struct edge{
	int v, w, nxt;
}e[M<<1];

struct line{
	int u, v, w;
}l[M];

int n, m, head[N], cur[N], dep[N], cnt=1, lab, ans;

inline void init(int u, int v, int w){
	e[++cnt]={v, w, head[u]}, head[u]=cnt;
}

bool bfs(const int s, const int t){
	memset(dep, 0, sizeof dep), memcpy(cur, head, sizeof head);
	queue<int> q; q.push(s), dep[s]=1;
	while(!q.empty()){
		int u=q.front(), v; q.pop();
		for(int i=head[u]; i; i=e[i].nxt)
			if(!dep[v=e[i].v] && e[i].w) dep[v]=dep[u]+1, q.push(v);
	}
	return dep[t];
}

int dfs(int now, int s, const int t){
	if(now==t || !s) return s;
	int res=0, v, tmp;
	for(int &i=cur[now]; i; i=e[i].nxt)
		if(dep[v=e[i].v]==dep[now]+1 && e[i].w){
			tmp=dfs(v, min(s-res, e[i].w), t);
			if(tmp==0) {dep[v]=-1; continue;}
			e[i].w-=tmp, e[i^1].w+=tmp, res+=tmp;
			if(res==s) return res;
		}
	return res;
}

int dinic(const int s, const int t){
	int res=0;
	while(bfs(s, t)) res+=dfs(s, INF, t);
	return res;
}

signed main()
{
	ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
	cin>>n>>m>>lab;
	F(i, 1, m) cin>>l[i].u>>l[i].v>>l[i].w;
	int w=l[lab].w;
	F(i, 1, m) if(l[i].w<=w && i!=lab) init(l[i].u, l[i].v, w-l[i].w+1), init(l[i].v, l[i].u, w-l[i].w+1);
	cout<<dinic(l[lab].u, l[lab].v);
 	return 0;
}
