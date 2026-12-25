为啥 $O(\frac{n^4}w)$ 做法需要卡常啊，目前最优解（被抢了）。

我们把一整个格子放一起来考虑，显然有两种情况：
1. 先吃格子中上面的一块（指包含了当前格子的上边界），再吃下面的，此时可以立即吃到下面的；
2. 先吃下面的，再吃上面的。

可以发现如果当前单元格选择了方案 $1$，并且这个格子是 $\textbf{N}$，那么就需要这个格子上面的单元格和左边的单元格都先被吃掉，才能吃当前格子；如果选择方案 $2$ 或者当前格子是 $\textbf{Z}$，那么通过分讨也能得到类似的结论。

假设当前格子是 $\textbf{N}$，选择方案 $1$，我们发现，无论上面的格子和左边的格子是什么，都只有一种方案可以选择（具体是哪种需要分讨），那么方案 $2$ 或者当前格子是 $\textbf{Z}$ 也是类似的。所以，在固定了方案且不吃额外的三明治时，吃的方案是唯一的，只要通过 bfs，算出每个格子在两种方案下所需要吃掉的前置格子，然后类似于拓扑图上 dp 一样转移就行了，时间复杂度 $O(n^4)$，容易发现，使用 `bitset` 优化，时间复杂度为 $O(\frac{n^4}w)$。

时间复杂度显然可以通过，但空间复杂度爆了，不过容易发现，由于一个单元格最多能给上下左右的格子转移，所以离开 bfs 的队列后它的 `bitset` 就没用了，而由于是网格图 bfs，所以队列中至多有两个方案上对角线的格子，而其实点可能有网格的四个角，所以算出队列中最多有 $2\times4\times\Theta(n)=\Theta(n)$ 个单元格，因此，我们直接开 $3200$ 个 `bitset`，访问到没访问过的格子（这里将格子和方案捆绑在一起）后使其占用一个 `bitset`，而一个格子出队后将它的 `bitset` 标记为空闲，空间复杂度 $\Theta(\frac{n^3}w)$，可以通过。

代码里的分讨有点多。

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,m;
bitset<405*405>bs[8005];
stack<int>stk;
inline int calc(int x,int y){
	return (x-1)*m+y;
}
struct qwq{
	int id,x,y;
	void init(){
		if(!id){
			if(!stk.size())exit(1);
			id=stk.top();
			stk.pop();
			bs[id].reset();
			bs[id][calc(x,y)]=1;
		}
	}
	void clear(){
		stk.push(id);
		id=0;
	}
	void operator|=(const qwq&t){
		init();
		bs[id]|=bs[t.id];
	}
	int count(){
		return bs[id].count();
	}
};
qwq f[405][405],g[405][405];
char c[405][405];
int vis[405][405],vis2[405][405];
int ans[405][405],ans2[405][405];
int main(){
	// freopen("sandwich.in","r",stdin);
	// freopen("sandwich.out","w",stdout);
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n>>m;
	for(int i=1;i<=8000;i++){
		stk.push(i);
	}
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			cin>>c[i][j];
			f[i][j].x=g[i][j].x=i;
			f[i][j].y=g[i][j].y=j;
		}
	}
	for(int j=1;j<=m;j++){
		vis[1][j]++;
		vis2[n][j]++;
	}
	for(int i=1;i<=n;i++){
		if(c[i][1]=='Z')vis[i][1]++;
		else vis2[i][1]++;
		if(c[i][m]=='Z')vis2[i][m]++;
		else vis[i][m]++;
	}
	queue<array<int,3>>q;
	if(c[1][1]=='Z')q.push({1,1,1}),f[1][1].init();
	if(c[1][m]=='N')q.push({1,m,1}),f[1][m].init();
	if(c[n][1]=='N')q.push({n,1,2}),g[n][1].init();
	if(c[n][m]=='Z')q.push({n,m,2}),g[n][m].init();
	while(q.size()){
		int x=q.front()[0],y=q.front()[1],o=q.front()[2];
		q.pop();
		if(o==1)ans[x][y]=f[x][y].count();
		else ans2[x][y]=g[x][y].count();
		if(c[x][y]=='N'&&o==1){
			if(y>1&&c[x][y-1]=='N'){
				f[x][y-1]|=f[x][y];
				vis[x][y-1]++;
				if(vis[x][y-1]==2)q.push({x,y-1,1});
			}else if(y>1&&c[x][y-1]=='Z'){
				g[x][y-1]|=f[x][y];
				vis2[x][y-1]++;
				if(vis2[x][y-1]==2)q.push({x,y-1,2});
			}
			if(x<n){
				f[x+1][y]|=f[x][y];
				vis[x+1][y]++;
				if(vis[x+1][y]==2)q.push({x+1,y,1});
			}
		}
		if(c[x][y]=='N'&&o==2){
			if(y<m&&c[x][y+1]=='Z'){
				f[x][y+1]|=g[x][y];
				vis[x][y+1]++;
				if(vis[x][y+1]==2)q.push({x,y+1,1});
			}else if(y<m&&c[x][y+1]=='N'){
				g[x][y+1]|=g[x][y];
				vis2[x][y+1]++;
				if(vis2[x][y+1]==2)q.push({x,y+1,2});
			}
			if(x>1){
				g[x-1][y]|=g[x][y];
				vis2[x-1][y]++;
				if(vis2[x-1][y]==2)q.push({x-1,y,2});
			}
		}
		if(c[x][y]=='Z'&&o==1){
			if(y<m&&c[x][y+1]=='Z'){
				f[x][y+1]|=f[x][y];
				vis[x][y+1]++;
				if(vis[x][y+1]==2)q.push({x,y+1,1});
			}else if(y<m&&c[x][y+1]=='N'){
				g[x][y+1]|=f[x][y];
				vis2[x][y+1]++;
				if(vis2[x][y+1]==2)q.push({x,y+1,2});
			}
			if(x<n){
				f[x+1][y]|=f[x][y];
				vis[x+1][y]++;
				if(vis[x+1][y]==2)q.push({x+1,y,1});
			}
		}
		if(c[x][y]=='Z'&&o==2){
			if(y>1&&c[x][y-1]=='N'){
				f[x][y-1]|=g[x][y];
				vis[x][y-1]++;
				if(vis[x][y-1]==2)q.push({x,y-1,1});
			}else if(y>1&&c[x][y-1]=='Z'){
				g[x][y-1]|=g[x][y];
				vis2[x][y-1]++;
				if(vis2[x][y-1]==2)q.push({x,y-1,2});
			}
			if(x>1){
				g[x-1][y]|=g[x][y];
				vis2[x-1][y]++;
				if(vis2[x-1][y]==2)q.push({x-1,y,2});
			}
		}
		if(o==1)f[x][y].clear();
		else g[x][y].clear();
	}
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			if(vis[i][j]<2&&vis2[i][j]<2)cout<<-1<<" ";
			else if(vis[i][j]<2)cout<<ans2[i][j]*2<<" ";
			else if(vis2[i][j]<2)cout<<ans[i][j]*2<<" ";
			else cout<<min(ans[i][j],ans2[i][j])*2<<" ";
		}
		cout<<"\n";
	}
	return 0;
}//rp++
```

将 bitset 换为高级 bitset 后即可拿到最优解。
