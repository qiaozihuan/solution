# 部分分
首先我们可以考虑爆搜。就是从不同的炸弹出发寻找能满足条件的炸弹序列再取数量最小值。但是明显会超时。也可以写一个平方级别的暴力枚举，外层枚举炸弹，内层是它能炸到那些炸弹。得到表之后贪心做就可以了。
# 图论解法
那么我们考虑优化。考虑到也许可以把所有能够一点引爆 另一个点的炸弹节点连线，之后会发现一件事：仍旧需要暴力枚举去引爆。这个效率是特别低的，但是似乎无法解决。可以借助一个图

![](https://cdn.luogu.com.cn/upload/image_hosting/emq7vnsq.png)

从图中我们发现:
- 没有出度点**必须**引爆。
- 如果能有一个结构,能够使得任意两点之间建边，那么再在可以互相到达的边里面缩点，最后就可以解决了。创造它的目的就是缩点,然后统计答案。
  
那么我们可以建一棵线段树。既记录线段树普通的树边，也要记录叶子节点向其它节点的连边，表示由父节点到子节点可以引爆。出于空间方面的考虑，我们会直接用叶子节点（非虚拟节点，一个炸弹原本的编号）来连接。那么我们缩点之后就得到了有那些炸弹块可以通过**引爆一颗炸弹就可以引爆全部**。那么我们只需要统计炸弹块的数量即可。详细的查阅代码
```
#include<bits/stdc++.h>
using namespace std;

const int N = 2e5 + 5;

int TreeH; //线段树上一共有多少结点
//建树。既记录线段树普通的树边，也要记录叶子节点向其它节点的连边，表示u→v可以引爆 
vector<int> g[N << 2]; 
void Build(int u,int l,int r,int fa){ //建树 
	TreeH = max(TreeH,u);
	if(fa) g[fa].push_back(u);
	if(l == r) return;
	int mid = (l + r) >> 1;
	Build(u << 1,l,mid,u);
	Build(u << 1 | 1,mid + 1,r,u);
}
/*
将所有的u可以引爆的v连边。
出于空间方面的考虑，我们会直接用叶子节点（非虚拟节点，一个炸弹原本的编号）来连接 
*/ 
bool vis[N << 2]; 
void Update(int p,int u,int l,int r,int L,int R){  
	if(p == u) return;  
	if(L <= l && R >= r){
		g[p].push_back(u);
		vis[u] = 1;
		return;
	}
	int mid = (l + r) >> 1;
	if(mid >= L) Update(p,u << 1,l,mid,L,R);
	if(mid < R) Update(p,u << 1 | 1,mid + 1,r,L,R);
}
int Dfn[N << 2],low[N << 2],stk[N << 2],top,cnt;
bool in_stk[N << 2];
int sum,sccID[N << 2];
//缩点，方便最后判断入度的准确性，因为一个强连通分量没有其它入度需要引爆但错判入度导致不引爆。
void Tarjan(int u){ 
	Dfn[u] = low[u] = ++cnt;
	in_stk[u] = true;
	stk[++top] = u;
	int len = g[u].size();
	for(int i = 0;i < len;i++){
		int v = g[u][i];
		if(!Dfn[v]){
			Tarjan(v);
			low[u] = min(low[u],low[v]);
		}else if(in_stk[v]){
			low[u] = min(low[u],Dfn[v]);
		}
	}
	if(low[u] == Dfn[u]){
		sum ++;
		while(top){
			int t = stk[top--];
			in_stk[t] = false;
			sccID[t] = sum;
			if(t == u) {
				break;
			}
		}
	}
	return;
}
bool idx[N << 2];
void Query(int u,int l,int r,bool op){
	if(!vis[u] && !op) {
		idx[u] = true;	
	} else if(vis[u]) {
		op = true;
	}
	if(l == r) return;
	int mid = (l + r)/2;
	Query(u << 1,l,mid,op);
	Query(u << 1 | 1,mid+1,r,op);
}
int n,idx2[N << 2];
struct tree{
	int v;
	int l,r;
}tr[N];

int logd(int x) {
	int res = 1;
	while(res < x) {
		res <<= 1;
	}
	return res;
}
int rd[N << 2];
int main(){
	scanf("%d",&n);
	int mmar = -1;
	for(int i = 1;i <= n;i ++){
		int v,l,r;
		scanf("%d%d%d",&v,&l,&r);
		tr[i] = {v,v - l,v + r};
		mmar = max(mmar,tr[i].r);
	}
	int res = logd(mmar);
	Build(1,1,res,0);
	for(int i = 1,j = res;i <= res;i ++,j ++){
		idx2[i] = j;
	}
	for(int i = 1;i <= n;i++){
		int a = idx2[tr[i].v];
		vis[a] = true;
		Update(a,1,1,res,tr[i].l,tr[i].r);
	}
	Query(1,1,res,0);
	for(int i = 1;i <= TreeH;i++) {
		if(!Dfn[i] && !idx[i]) {
			Tarjan(i); 
		}
	}
	for(int i = 1;i <= TreeH;i++){
		if(idx[i]) {
			continue;
		}
		int len = g[i].size();
		for(int j = 0;j < len;j ++){
			int v = g[i][j];
			if(sccID[v] != sccID[i]){
				rd[sccID[v]]++;
			}
		}
	}
	int ans = 0;
	for(int i = 1;i <= sum;i++){
		if(!rd[i]){
			ans ++;
		}
	}
	printf("%d",ans);
	return 0;
}
```
