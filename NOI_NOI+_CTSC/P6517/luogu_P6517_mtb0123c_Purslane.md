# Solution

网络流模板题。容易看出，结盟关系是在相邻两个格子之间的，所以可以黑白二染色。

如果人没有那个奇怪的限制，很容易想到把黑格子放在左边，白格子放在右边，分别向源汇点连容量为 $a_{i,j}$ 的边，跑最大流之后看看所有与源汇点相连的边是否满流。

考虑一个人必定是上下找一个盟友，左右找一个盟友。于是把一个人拆成两个点，分别表示掌管上下盟友~~的神~~和掌管左右盟友。

输出的时候判断黑白格子间哪些边是满流的即可。

```cpp
#include<bits/stdc++.h>
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=70+5,MAXV=MAXN*MAXN*2,MAXE=MAXV*20,dx[5]={0,1,-1,0,0},dy[5]={0,0,0,1,-1};
int n,m,s,t,tot=1,tmp,al,a[MAXN][MAXN],id[MAXN][MAXN],hd[MAXV],cur[MAXV],dis[MAXV];
struct Edge {int to,nxt,w;}edge[MAXE];
void add_edge(int u,int v,int w) {
	edge[++tot]={v,hd[u],w},hd[u]=tot;
	edge[++tot]={u,hd[v],0},hd[v]=tot;
	return ;	
}
int bfs(void) {
	memset(dis,-1,sizeof(dis));
	queue<int> q; dis[s]=0,q.push(s);
	while(!q.empty()) {
		int u=q.front(); q.pop();
		cur[u]=hd[u];
		for(int i=hd[u];i;i=edge[i].nxt) {
			int to=edge[i].to,w=edge[i].w;
			if(!w||dis[to]!=-1) continue ;
			dis[to]=dis[u]+1,q.push(to);
		}
	}
	return dis[t]!=-1;
}
int dinic(int u,int mx) {
	if(u==t) return mx;
	int res=0;
	for(int i=cur[u];i;i=edge[i].nxt) {
		cur[u]=i;
		int to=edge[i].to,w=edge[i].w;
		if(!w||dis[to]!=dis[u]+1) continue ;
		int tmp=dinic(to,min(mx,w));
		if(tmp) {
			mx-=tmp,res+=tmp,edge[i].w-=tmp,edge[i^1].w+=tmp;
			if(mx==0) break ;
		} else dis[to]=-1;
	}
	return res;
}
vector<int> ans[3];
void add(int id,int x,int y,int z) {
	ans[id].push_back(x),ans[id].push_back(y),ans[id].push_back(z);
	return ;	
}
int G[MAXN*MAXN][MAXN*MAXN];
int main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>m;
	ffor(i,1,n) ffor(j,1,m) cin>>a[i][j],al+=a[i][j],id[i][j]=(i-1)*m+j;
	t=n*m*2+1;
	ffor(i,1,n) ffor(j,1,m) {
		if(!a[i][j]) continue ;
		if(a[i][j]==2) {
			if((i+j)&1) add_edge(s,id[i][j],1),add_edge(s,id[i][j]+n*m,1);
			else add_edge(id[i][j],t,1),add_edge(id[i][j]+n*m,t,1);
		}
		else {
			if((i+j)&1) add_edge(s,id[i][j],a[i][j]);
			else add_edge(id[i][j],t,a[i][j]);	
		}
		if((i+j)&1) {
			ffor(dir,1,4) {
				int x=i+dx[dir],y=j+dy[dir];
				if(x<1||y<1||x>n||y>m) continue ;
				if(dir<=2) add_edge(id[i][j],id[x][y],1);
				else {
					add_edge(n*m+id[i][j],n*m+id[x][y],1);
					if(a[x][y]!=2&&a[i][j]!=2) add_edge(id[i][j],id[x][y],1);
					if(a[i][j]!=2) add_edge(id[i][j],id[x][y]+n*m,1);
					if(a[x][y]!=2) add_edge(n*m+id[i][j],id[x][y],1);
				}
			}
		}
	}
	int mzx=0;
	while(bfs()) while(tmp=dinic(s,1000000)) mzx+=tmp;
	if(al!=mzx*2) cout<<"Impossible!";
	else {
		ffor(i,1,n) ffor(j,1,m) {
			if((i+j)&1) {
				int u=id[i][j];
				for(int i=hd[u];i;i=edge[i].nxt) {
					int to=edge[i].to,w=edge[i].w;
					if(!w&&to!=s) {
						int v=to;
						if(v>n*m) v-=n*m;
						G[u][v]=G[v][u]=1;
					}
				}
				for(int i=hd[u+n*m];i;i=edge[i].nxt) {
					int to=edge[i].to,w=edge[i].w;
					if(!w&&to!=s) {
						int v=to;
						if(v>n*m) v-=n*m;
						G[u][v]=G[v][u]=1;
					}
				}
			}
		}
		ffor(i,1,n) {
			ans[0].clear(),ans[1].clear(),ans[2].clear();
			ffor(j,1,m) {
				if(!a[i][j]) add(0,0,0,0),add(1,0,0,0),add(2,0,0,0);	
				else add(0,0,G[id[i][j]][id[i-1][j]],0),add(1,G[id[i][j]][id[i][j-1]],2,G[id[i][j]][id[i][j+1]]),add(2,0,G[id[i][j]][id[i+1][j]],0);
			}
			for(auto v:ans[0]) {
				if(v==0) cout<<'.';
				if(v==2) cout<<'O';
				if(v==1) cout<<'X';	
			}
			cout<<'\n';
			for(auto v:ans[1]) {
				if(v==0) cout<<'.';
				if(v==2) cout<<'O';
				if(v==1) cout<<'X';	
			}
			cout<<'\n';
			for(auto v:ans[2]) {
				if(v==0) cout<<'.';
				if(v==2) cout<<'O';
				if(v==1) cout<<'X';	
			}
			cout<<'\n';
		}
	}
	return 0;
}
```
