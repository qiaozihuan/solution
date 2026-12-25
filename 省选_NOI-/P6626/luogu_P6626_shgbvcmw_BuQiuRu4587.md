没有边分治题解，我来一发。

感觉是比较板子的边分治（第一次写这东西）。

首先要发现询问 `x k` 就是找有多少距离 $x$ 长度为 $k$ 的点。

边分治先重新建图，使每个节点的儿子最多只有两个，设虚边的权值为 $0$，其他为 $1$。

考虑一次分治对答案的贡献，这条边把子树分为了两个部分。

设这条边的权值为 $val$（因为是边分治，会建虚点和虚边，所以你要考虑边权的问题），连接了点 $u,v$，那么假如在第一的部分走过的权值为 $dis1$，第二部分为 $dis2$，那么这条路径的长度为 $dis1+dis2+val$。

于是我们对于一个第一部分的点 $x$，假如它上面有一次询问 $k$。则本次分治中的路径对答案的贡献为 $dis2_{k-dis1-val}$。其中 $dis2_x$ 为右侧中以 $v$ 开头长度为 $x$ 的链的个数，$dis1$ 为 $u$ 到 $x$ 的距离。

你发现 $dis2_x$ 和每个 $dis$ 都是可以一次 `dfs` 中预处理出来的。计算第二部分点上的答案做法同理，那么你把询问挂在点上，继续分治下去就做完了。

但直接按这种思路写下去会挂，因为你把最后走到了一个虚点上的路径也计入了答案，但是对于虚点，这是你自己建出的东西，它并不存在于原树，相当于计重了，所以在预处理 $dis2_x$ 的时候，若最后端点是虚点，你不要把它记上去就好了。

时间复杂度 $O(n\log n+m\log n)$，但常数略大qwq。

代码如下：

```cpp
#include<bits/stdc++.h>
using namespace std;
int tt;
vector<int> E[200001];
struct edge{
	int from,to,val,vis;
}e[200001<<1];int head[200001],S;
void addedge(int x,int y,int z){
	e[++S].to=y,e[S].val=z;
	e[S].from=head[x],head[x]=S;
}
int n,m;
void buildtree(int now,int fa){
	int las=0;
	for(int u:E[now]){
		if(u==fa) continue;
		if(!las) las=now;
		else{
			addedge(las,++n,0);
			addedge(n,las,0);
			las=n;
		}
		addedge(las,u,1);
		addedge(u,las,1);
		buildtree(u,now);
	}
}
struct node{
	int len,id;
};vector<node> q[200001];
int ans[200001],du[200001];
int X,Y,Val,pos,minnsize,size[200001],all;
void find(int now,int fa){
	size[now]=1;
	for(int i=head[now];i;i=e[i].from){
		int u=e[i].to;
		if(u==fa||e[i].vis) continue;
		find(u,now);
		size[now]+=size[u];
		if(max(size[u],all-size[u])<minnsize){
			minnsize=max(size[u],all-size[u]);
			X=now,Y=u;
			Val=e[i].val;pos=i;
		}
	}
}
int dis1[200001],dis2[200001];
int size1,size2;
void dfs(int now,int fa,int sum,bool op,bool can){
	if(can){
		if(op==1) dis1[sum]++,size1++;
		else dis2[sum]++,size2++;
	}
	for(int i=head[now];i;i=e[i].from){
		int u=e[i].to;
		if(u==fa||e[i].vis) continue;
		dfs(u,now,sum+e[i].val,op,e[i].val);
	}
}
void dfs2(int now,int fa,int sum,bool op){
	for(auto u:q[now]){
		if(u.len-sum-Val<0) continue;
		if(op==1){
			ans[u.id]+=dis2[u.len-sum-Val];
		}
		else{
			ans[u.id]+=dis1[u.len-sum-Val];
		}
	}
	for(int i=head[now];i;i=e[i].from){
		int u=e[i].to;
		if(u==fa||e[i].vis) continue;
		dfs2(u,now,sum+e[i].val,op);
	}
}
void solve(int root){
	find(root,root);
	e[pos].vis=e[pos^1].vis=1;
	if(size[root]==1) return ;
	size1=size2=0;
	dfs(X,Y,0,1,e[pos].val);
	dfs(Y,X,0,0,e[pos].val);
	dfs2(X,X,0,1);
	dfs2(Y,Y,0,0);
	for(int i=0;i<=max(size1,size2);i++) dis1[i]=dis2[i]=0;
	int S1=size1,S2=size2,X_=X,Y_=Y;
	minnsize=1e9;
	all=S1;
	solve(X_);
	minnsize=1e9;
	all=S2;
	solve(Y_);
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin>>tt;
	while(tt--){
		S=1;
		cin>>n>>m;
		for(int i=1;i<n;i++){
			int x,y;cin>>x>>y;
			du[x]++,du[y]++;
			E[x].push_back(y);
			E[y].push_back(x);
		}
		buildtree(1,1);
		for(int i=1;i<=m;i++){
			int x,k;cin>>x>>k;
			if(k==1) ans[i]=du[x];
			else if(k) q[x].push_back((node){k,i});
			else ans[i]=1;
		}
		minnsize=1e9,all=n;
		solve(1);
		for(int i=1;i<=m;i++){
			cout<<ans[i]<<'\n';
		}
		memset(e,0,sizeof(e));
		memset(head,0,sizeof(head));
		for(int i=1;i<=n;i++){
			E[i].clear(),q[i].clear();
			ans[i]=0;
			du[i]=0;
		}
	}
}
```
