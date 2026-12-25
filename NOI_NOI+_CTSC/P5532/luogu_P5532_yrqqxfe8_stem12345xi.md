## 思路：
考虑图论建模。在每个连通块内部建边权为 $0$ 的边，在空格处纵向建边权为 $1$ 的边，这样每个点到底部的最短路就是这个点**总共**下落的距离。然后跑 01bfs 就行了。
## AC代码：
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=1e6+10;
int n,m,cnt,pre[N],dis[N],dir[4][2]={{1,0},{-1,0},{0,1},{0,-1}};
char s[N],ans[N];
struct Node{
    int x,y;
};
int getid(int x,int y){return (x-1)*m+y;}
bool in(int x,int y){return x>=1&&x<=n&&y>=1&&y<=m;}
struct E{
	int f,t,n,v;
}e[4*N];
void add(int x,int y,int v){
    cnt++;
    e[cnt].f=x;
    e[cnt].t=y;
    e[cnt].v=v;
    e[cnt].n=pre[x];
    pre[x]=cnt;
}
void bfs(){ //01bfs
	memset(dis,0x3f,sizeof(dis));
	deque<int>dq;
	for(int y=1;y<=m;y++){
		int id=getid(n,y);
		dis[id]=0;
		dq.push_back(id);
	}
	while(!dq.empty()){
		int cur=dq.front();
		dq.pop_front();
		for(int j=pre[cur];j;j=e[j].n){
			int to=e[j].t,val=e[j].v;
			if(dis[cur]+val<dis[to]){
				dis[to]=dis[cur]+val;
				if(val==0){
					dq.push_front(to);
				}
				else{
					dq.push_back(to);
				}
			}
		}
	}
}
signed main(){
	cin>>n>>m;
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			cin>>s[getid(i,j)];
			ans[getid(i,j)]='.';
		}
	}	
	for(int x=1;x<=n;x++){
		for(int y=1;y<=m;y++){
			int u=getid(x,y);
			if(s[u]=='#'){  //同一个连通块内部的相邻#之间连权值为0的边
				for(int i=0;i<4;i++){
					int nx=x+dir[i][0],ny=y+dir[i][1];
					if(in(nx,ny)&&s[getid(nx,ny)]=='#'){
						int v=getid(nx,ny);
						add(u,v,0);
					}
				}
			}
			if(x>1){
				int v=getid(x-1,y);
				if(s[u]=='.'){  //当前是'.'，可以增加距离 
					add(u,v,1);
				}
				if(s[u]=='#'&&s[v]=='.'){  //当前是'#'，上方是'.'，不增加下落距离
					add(u,v,0);
				}
			}
		}
	}
	bfs();
	for(int x=1;x<=n;x++){
		for(int y=1;y<=m;y++){
			int cur=getid(x,y);
			if(s[cur]=='#'){
				ans[getid(x+dis[cur],y)]='#';
			}
		}
	}
	for(int x=1;x<=n;x++){
		for(int y=1;y<=m;y++){
			cout<<ans[getid(x,y)];
		}
		cout<<"\n";
	}
	return 0;
}
```
