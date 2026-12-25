从题目中的示例可以发现有些洞本质上是一体的，需要合并以方便计算，从这个角度考虑。

考虑怎样的洞应该合并：首先，如果两个洞是八连通的，那么他们需要合并，因为没有老鼠可以只从一个洞下方穿过。\
其次，注意到下面数据：
```
.....
.#...
...#.
..#..
.....
```
答案为 `2`，这是因为坐标 `(3,3)` 实际上是不能到达终点的，是无用的点，我们也应把他当作洞来看待。我们可以通过从起点和从终点两次 $\operatorname{BFS}$ 来求出哪些点不可达或者无法到达终点，这样的无用点我们直接视作洞。

这样缩完之后，每个洞都可以为区分老鼠做贡献（除了与边界连通的以外），答案就是不与边界连通的障碍（包括原洞和无用点）的八连通块个数加一，若起点无法到达终点，则答案为 `0`。
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=2010;
int vis[N][N],n,m,a[N][N];
char c;
pair<int,int>dir[8]={{1,0},{0,1},{-1,0},{0,-1},{1,1},{1,-1},{-1,1},{-1,-1}};
queue<pair<int,int> >q;
void bfs(int type){
	pair<int,int>s;
	if(type==1) s={1,1};
	else s={n,m};
	int l=(type&2);
	q.push(s);
	vis[s.first][s.second]|=type;
	while(!q.empty()){
		pair<int,int>u=q.front();
		q.pop();
		for(int i=l;i<l+2;i++){
			pair<int,int>v(u.first+dir[i].first,u.second+dir[i].second);
			if(v.first<1||v.first>n||v.second<1||v.second>m||vis[v.first][v.second]&type||a[v.first][v.second])
				continue;
			vis[v.first][v.second]|=type;
			q.push({v.first,v.second});
		}
	}
}
void find(pair<int,int>s){
	q.push(s);
	vis[s.first][s.second]=3;
	while(!q.empty()){
		pair<int,int>u=q.front();
		q.pop();
		for(int i=0;i<8;i++){
			pair<int,int>v(u.first+dir[i].first,u.second+dir[i].second);
			if(v.first<0||v.first>n+1||v.second<0||v.second>m+1||vis[v.first][v.second]==3)
				continue;
			vis[v.first][v.second]=3;
			q.push({v.first,v.second});
		}
	}
}
int ans;
int main(){
	cin>>n>>m;
	for(int i=1;i<=n;i++)
		for(int j=1;j<=m;j++)
			cin>>c,a[i][j]=(c=='#');
	bfs(1);bfs(2);
	if(vis[1][1]!=3){
		cout<<0;
		return 0;
	}
	find({0,0});
	for(int i=1;i<=n;i++)
		for(int j=1;j<=m;j++)
			if(vis[i][j]-3)
				ans++,find({i,j});
	cout<<ans+1;
	return 0;
}
```
