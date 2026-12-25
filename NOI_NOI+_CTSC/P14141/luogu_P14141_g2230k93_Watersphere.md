出题人题解。

## Solution

考虑在某个时刻 $T$，敌方可能到达的位置是一条 $x+y$ 相同的斜线，那么在这一时刻发出的迫击炮，有效的打击位置是该斜线的一段区间。

由此考虑一个转化，相当于花费该迫击炮的代价对这一小段斜线区间设立障碍，要求所有障碍设立后敌方没有一条行进路径在不经过障碍的前提下能够到达大本营。

### Subtask 1

暴力枚举每个迫击炮每个时刻是否开火，然后 DP 检查，由于 $n+m-2$ 时刻一定不开火，总复杂度 $O(2^{k \cdot (n+m-3)} knm)$ 或 $O(2^{k \cdot (n+m-3)} nm)$

### Subtask 2

只需考虑能否阻拦所有路径，分类讨论计算一下贡献即可。

### Subtask 3

忽略只包含 $(1,1)$ 和 $(1,m)$ 的迫击炮之后，取剩下的迫击炮炮弹消耗量最小值即可。

### Subtask 4

考虑怎么实现上述转化，发现这个问题很类似最小割问题，可以预处理每个迫击炮区间的每条斜线，考虑从斜线左下角向斜线右上角再往右上角一格连一条边权为该迫击炮的代价的有向边。

又因为可能有两条边不是首尾相连但仍然可以阻拦敌方的情况，这时候设前一条边的尾坐标为 $(x_t,y_t)$，后一条边的首为 $(x_h,y_h)$，则这两条边可以阻拦敌方的条件是 $x_t \le x_h,y_t \ge y_h$，于是可以对于每个网格上的格点 $(x,y)$ 向所有满足 $x \le x_h,y \ge y_h$ 的点 $(x_h,y_h)$ 各连接一条边权为 $0$ 的有向边来实现。

对于起点，可以向 $\lbrace (x,1) | 1 \le x \le n \rbrace$ $\bigcup$ $\lbrace (n,y) | 1 \le y \le m \rbrace$ 连有向零权边。  
对于终点，可以从 $\lbrace (0,y) | 1 \le y \le m \rbrace$ $\bigcup$ $\lbrace (x,m+1) | 0 \le x \le n \rbrace$ 向终点连有向零权边。

有个细节是经过 $(1,1)$ 与 $(n,m)$ 是非法的，应该把这两个点删掉。

最小代价即为最短路。对于输出方案，最短路经过的边属于的迫击炮在该边代表的时刻开火。

$n,m,k$ 同阶，总边数为 $n^2m^2$，时间复杂度为 $O(n^2m^2\log{n^2m^2})$。

同时这个 Subtask 也是给一些高复杂度做法，以及神秘优化建图方法。

### Subtask 5

我们发现 $(x,y)$ 向所有满足 $x \le x_h,y \ge y_h$ 的点 $(x_h,y_h)$ 各连接一条边权为 $0$ 的有向边的边数太多了，于是可以转化为所有 $(x,y)$ 分别向 $(x,y-1)$ 和 $(x+1,y)$ 连一条边权为 $0$ 的有向边，和上面建图方式是等价的，总边数为 $nm+k(n+m)=O(n^2)$。

时间复杂度为 $O(n^2\log n^2)$。

### 代码
```
#include<bits/stdc++.h>
using namespace std;
int n,m,k,s,t,xl,yl,xr,yr,ans[1010][2020],dis[1100200];
bool vis[1100200];
inline int gx(int p){return (p-1)/(m+1);}
inline int gy(int p){return (p-1)%(m+1)+1;}
inline int gcod(int x,int y){return x*(m+1)+y;}
struct node{
	int to,dis,bel,tim;
};
vector<node> g[1100200],h[1100200];
struct nod{
	int to,dis;
	bool operator < (const nod &rhs) const {return dis>rhs.dis;}
};
priority_queue<nod> q;
inline void add(int from,int to,int dis,int bel,int tim){g[from].push_back({to,dis,bel,tim}),h[to].push_back({from,dis,bel,tim}); return;}
void dij(){
	for(int i=1;i<=t;i++) dis[i]=1e9;
	dis[s]=0,q.push({s,0});
	while(q.size()){
		auto now=q.top(); q.pop(); int pos=now.to;
		if(vis[pos]) continue;
		vis[pos]=1;
		for(auto now:g[pos]){
			int to=now.to,d=now.dis;
			if(dis[to]>dis[pos]+d) dis[to]=dis[pos]+d,q.push({to,dis[to]});
		}
	}
	return;
}
void construct(){
	s=n*(m+1)+m+2,t=s+1;
	for(int i=1;i<=k;i++){
		cin>>xl>>yl>>xr>>yr;
		int siz=(xr-xl+1)*(yr-yl+1),posl=gcod(xl,yl),posr=gcod(xr,yr),posu=gcod(xl-1,yl+1);
		while(posl<=posr){
			if(posl!=m+2&&posl!=n*(m+1)+m) add(posl,posu,siz,i,gx(posl)+gy(posl)-2);
			if(gx(posl)<gx(posr)) posl+=m+1;
			else posl++;
			if(gy(posu)<=gy(posr)) posu++;
			else posu+=m+1;
		}
	}
	for(int i=1;i<=n;i++) add(s,gcod(i,1),0,0,0),add(gcod(i,m+1),t,0,0,0);
	for(int j=1;j<=m;j++) add(s,gcod(n,j),0,0,0),add(gcod(0,j),t,0,0,0);
	add(gcod(0,m+1),t,0,0,0);
	for(int i=1;i<n;i++){
		for(int j=2;j<=m;j++) add(gcod(i,j),gcod(i,j-1),0,0,0),add(gcod(i,j),gcod(i+1,j),0,0,0);
	}
	return;
}
void write(){
	for(int pos=t;pos!=s;){
		for(auto now:h[pos]){
			int to=now.to,d=now.dis,bel=now.bel,tim=now.tim;
			if(dis[to]+d==dis[pos]){ans[bel][tim]=1,pos=to; break;}
		}
	}
	for(int i=1;i<=k;i++){
		for(int j=1;j<=n+m-2;j++) cout<<ans[i][j]<<" ";
		cout<<"\n";
	}
	return;
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n>>m>>k;
	construct(),dij();
	if(dis[t]==1e9){
		cout<<"Impossible!";
		return 0;
	}
	else cout<<dis[t]<<"\n";
	write();
	return 0;
}
```
