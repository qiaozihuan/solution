在无向图上称为无向图地理游戏（UVG 游戏）。

具体证明如下：

### UVG 游戏
全名：Undirected Vertex Geography Game

无向图地理游戏，指在一个无向图中，只有一个起点，上面有一个棋子，两个玩家轮流沿着边推动棋子，不能走重复的点，无法行动则失败。

### 结论
如果无向图 $G$ 的所有最大匹配都经过起点，则先手必胜；否则如果存在一组最大匹配使得该匹配不经过起点，则先手必败。

### 证明
仍然从两个方面来证明充要，采用反证法。

+ 无向图 $G$ 的所有最大匹配都经过起点，则先手必胜。

证明：先手策略为 move-along，即顺着最大匹配走，此时后手一定走了一条非匹配边。

假设先手失败，则当前仅当走到了一个非匹配点，此时没有另外的出边了，但是注意到我们可以将走过的路径反转，这样仍然是最大匹配，且不再经过起点，所以假设不成立，先手必胜。

+ $G$ 存在一组最大匹配使得该匹配不经过起点，则先手必败。

证明：先手随便选一个点走，此时后手策略为 move-along $MM$，假设先手获胜，则一定走到了一个非匹配点，而起点也是非匹配点，容易发现这是一条增广路，可以将匹配扩大，所以不符合最大匹配，假设不成立，先手必败。


因此本题只需要判断每个点是否在二分图所有的最大匹配中，每次删掉一个点暴力增广一次即可。

### Code
```cpp
#include <bits/stdc++.h>
#define pii pair<int,int>
using namespace std;
const int N=5e3+5,M=1e5+5;
int n,m;
char s[N][N];
int id[N][N];
int tot;
vector<int> g[M];
vector<pii> st;
int xlink[M],ylink[M],pre[M];
queue<int> q;
bool check(int y){
	if(ylink[y]){
		q.push(ylink[y]);
		return 0;
	}
	while(y){
		ylink[y]=pre[y];
		swap(xlink[pre[y]],y);
	}
	return 1;
}
int bfs(int p){
	while(!q.empty()) q.pop();
	for(int i=1;i<=tot;i++){
		if(i==p) continue;
		if(!xlink[i]) q.push(i);
		pre[i]=0;
	}
	while(!q.empty()){
		int x=q.front();
		q.pop();
		for(auto y:g[x]){
			if(y==p||pre[y]) continue;
			pre[y]=x;
			if(check(y)) return 1;
		}
	}
	return 0;
}
int work(int x){
	int cnt=0;
	for(int i=1;i<=tot;i++) xlink[i]=ylink[i]=pre[i]=0;
	while(bfs(x)) cnt++;
	return cnt;
}
int main(){
	scanf("%d%d",&n,&m);
	for(int i=1;i<=n;i++){
		scanf("%s",s[i]+1);
		for(int j=1;j<=m;j++) if(s[i][j]!='#') id[i][j]=++tot;
	}
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			if(i+j&1){
				if(id[i-1][j]) g[id[i][j]].push_back(id[i-1][j]);
				if(id[i][j-1]) g[id[i][j]].push_back(id[i][j-1]);
				if(id[i+1][j]) g[id[i][j]].push_back(id[i+1][j]);
				if(id[i][j+1]) g[id[i][j]].push_back(id[i][j+1]);
			}
		}
	}
	int cnt=work(0);
	//printf("%d\n",cnt);
	//for(int i=1;i<=tot;i++) printf("%d %d %d\n",i,xlink[i],g[i].size());
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			if(s[i][j]=='#') continue;
			int x=id[i][j];
			if(i+j&1){
				if(xlink[x]){
					int y=xlink[x];
					xlink[x]=0,ylink[y]=0;
					if(bfs(x)) st.push_back({i,j});
					else xlink[x]=y,ylink[y]=x;
				}else st.push_back({i,j});
			}else{
				int y=x;
				if(ylink[y]){
					x=ylink[y];
					xlink[x]=0,ylink[y]=0;
					if(bfs(y)) st.push_back({i,j});
					else xlink[x]=y,ylink[y]=x;
				}else st.push_back({i,j});				
			}
			//if(cnt==work(id[i][j])) st.push_back({i,j});
			//printf("%d %d %d %d\n",i,j,cnt,work(id[i][j]));
		}
	}
	if(st.empty()) printf("LOSE");
	else{
		printf("WIN\n");
		for(auto tmp:st) printf("%d %d\n",tmp.first,tmp.second);
	}
	return 0;
}
```
