## 思路

首先，可以注意到，每一个空地在两个方向上最多被打中一次。

这个可以反证。

假设一个空地被两个炮台从横向打中。

如果激光是同向的，那么激光路径短的那个炮台肯定在另一个激光的路径上，该炮台就会被打倒。

如果是反向的，那一道激光就可以顺着另一道激光打中那个炮台。

竖向同理。

那么，我们就可以模拟每一个炮台每种放置方式下激光的路径，检测是否合法。

对于每个空地，记录下从横向、竖向打中它的炮台是哪个、怎么放的。

要不是横向打中一个空地，要不就是竖向，这是一个或的关系，所以就可以转化成一个 2-SAT 问题。

但这题细节比较多，有点难调。

首先，这是多测，要初始化。

其次，还要特判掉只被一个炮台打中的空地和只有一种摆放方式的炮台。

## 代码


```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define ull unsigned long long
#define F(i,l,r) for(int i=l;i<=r;i++)
#define UF(i,r,l) for(int i=r;i>=l;i--)
#define p_q priority_queue
#define pb push_back
#define mk make_pair
#define pii pair<int,int> 
#define ve vector
#define endl '\n'
#define fi first
#define se second
#define INF 0x3f3f3f3f
#define lowbit(x) (x&(-x))
int n,m,cnt=0;
char a[55][55];
struct node{
	int x,y,f0,f1;
}b[2505];
int c[55][55][3],d[55][55][3];
bool dfs(int x,int y,int dx,int dy){
	x+=dx;
	y+=dy;	
	if(x<1||x>n||y<1||y>m||a[x][y]=='#') return 1;
	if(a[x][y]=='-'||a[x][y]=='|') return 0;
	if(a[x][y]=='.') return dfs(x,y,dx,dy);
	if(a[x][y]=='\\'){
		swap(dx,dy);
		return dfs(x,y,dx,dy);
	}
	if(a[x][y]=='/'){
		dx=-dx;
		dy=-dy;
		swap(dx,dy);
		return dfs(x,y,dx,dy);
	}
}
void dfs_(int x,int y,int dx,int dy,int k,int id,bool f){
	x+=dx;
	y+=dy;	
	if(x<1||x>n||y<1||y>m||a[x][y]=='#') return ;
	c[x][y][k]=id;
	d[x][y][k]=f;
	if(a[x][y]=='-'||a[x][y]=='|') return ;
	if(a[x][y]=='.') dfs_(x,y,dx,dy,k,id,f);
	if(a[x][y]=='\\'){
		swap(dx,dy);
		dfs_(x,y,dx,dy,3-k,id,f);
	}
	if(a[x][y]=='/'){
		dx=-dx;
		dy=-dy;
		swap(dx,dy);
		dfs_(x,y,dx,dy,3-k,id,f);
	}
}
ve<int>g[5005];
int low[5005],dfn[5005],tot=0,to=0,bl[5005],vis[5005];
stack<int>s;
void add_edge(int x,int A,int y,int B){
	if(!A&&!B){
		g[x].pb(y+cnt);
		g[y].pb(x+cnt);
	}
	if(A&&!B){
		g[x+cnt].pb(y+cnt);
		g[y].pb(x);
	}
	if(!A&&B){
		g[x].pb(y);
		g[y+cnt].pb(x+cnt);
	}
	if(A&&B){
		g[x+cnt].pb(y);
		g[y+cnt].pb(x);
	}
}
void tarjan(int x){
	dfn[x]=++tot;
	low[x]=tot;
	vis[x]=1;
	s.push(x);
	for(auto y:g[x]){
		if(!dfn[y]){
			tarjan(y);
			low[x]=min(low[x],low[y]);
		}else if(vis[y]){
			low[x]=min(low[x],dfn[y]);
		}
	}
	if(low[x]==dfn[x]){
		to++;
		vis[x]=0;
		bl[x]=to;
		while(s.size()&&s.top()!=x){
			vis[s.top()]=0;
			bl[s.top()]=to;
			s.pop();
		}
		s.pop();
	}
}
void solve(){
	cin>>n>>m;
	cnt=0;
	tot=0;
	to=0;
	memset(low,0,sizeof low);
	memset(dfn,0,sizeof dfn);
	memset(bl,0,sizeof bl);
	memset(vis,0,sizeof vis);
	while(s.size()) s.pop();
	for(int i=1;i<=5000;i++) g[i].clear();
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			char cc;
			cin>>cc;
			a[i][j]=cc;
			c[i][j][1]=0;
			c[i][j][2]=0;
			if(cc=='-'||cc=='|'){
				cnt++;
				b[cnt].f0=0;
				b[cnt].f1=0;
				b[cnt].x=i;
				b[cnt].y=j;
			}
		}
	}
	for(int i=1;i<=cnt;i++){
		if(dfs(b[i].x,b[i].y,1,0)&&dfs(b[i].x,b[i].y,-1,0)){
			b[i].f0=1;
			dfs_(b[i].x,b[i].y,1,0,1,i,0);
			dfs_(b[i].x,b[i].y,-1,0,1,i,0);
		}	
		if(dfs(b[i].x,b[i].y,0,1)&&dfs(b[i].x,b[i].y,0,-1)){
			b[i].f1=1;
			dfs_(b[i].x,b[i].y,0,1,2,i,1);
			dfs_(b[i].x,b[i].y,0,-1,2,i,1);
		}
		if(!b[i].f0&&!b[i].f1){
			puts("IMPOSSIBLE");
			return ;
		}
	}
	for(int i=1;i<=cnt;i++){
		if(!b[i].f0) add_edge(i,1,i,1);
		if(!b[i].f1) add_edge(i,0,i,0);
	}
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			if(a[i][j]=='.'){
				if(!c[i][j][1]&&!c[i][j][2]){
					puts("IMPOSSIBLE");
					return ;
				}
				if(!c[i][j][2]){
					add_edge(c[i][j][1],d[i][j][1],c[i][j][1],d[i][j][1]);
				}else if(!c[i][j][1]){
					add_edge(c[i][j][2],d[i][j][2],c[i][j][2],d[i][j][2]);
				}else{
					add_edge(c[i][j][1],d[i][j][1],c[i][j][2],d[i][j][2]);
				}
			}
		}
	}
	for(int i=1;i<=2*cnt;i++) if(!dfn[i]) tarjan(i);
	for(int i=1;i<=cnt;i++){
		if(bl[i]==bl[i+cnt]){
			puts("IMPOSSIBLE");
			return ;
		}
	}
	puts("POSSIBLE");
	for(int i=1;i<=cnt;i++){
		if(bl[i]<bl[i+cnt]){
			a[b[i].x][b[i].y]='-';
		}else a[b[i].x][b[i].y]='|';
	}
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			cout<<a[i][j];
		}
		cout<<endl;
	}
}
int main(){
	int _;
	cin>>_;
	while(_--) solve();
    return 0;
}
```
