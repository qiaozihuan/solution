超级喵喵题。

考虑一些性质，我们的走法实际上只有两种，要么直接滑行到下一个冰块的位置，代价为 $1$，要么先往一个方向走，再朝反方向走，这样利用第一次留下来的冰块，可以移动到一个相邻位置，代价为 $2$。

这个东西显然最短路，时间复杂度 $O(n^2\log n)$。

然后这个东西为什么是对的呢？你发现假如我需要利用一个冰块，我无论如何最后一定会走到这个冰块的相邻位置，走到这个位置的最小代价显然就是 $2$。如果我一个冰块没有利用到，那我就是直接移动。于是这两种情况就包含了所有方案。
```
const int N=1000+5,M=N*N;
int n,m,s,T;
int a[N][N],t[N][N],dis[M],vis[M];
vector<pii> to[M];
int id(int x,int y){return (x-1)*m+y;}
void add(int a,int b,int c){to[a].pb(mkp(b,c));}
priority_queue<pii,vector<pii>,greater<pii> >q;
int dijkstra(){
	memset(dis,0x3f,sizeof dis);
	dis[s]=0;
	q.push(mkp(0,s));
	while(!q.empty()){
		int u=q.top().se; q.pop();
		if(vis[u])continue; vis[u]=1;
		for(auto e:to[u]){
			int v=e.fi,w=e.se;
			if(dis[v]>dis[u]+w){
				dis[v]=dis[u]+w;
				q.push(mkp(dis[v],v));
			}
		}
	}
    if(dis[T]>M)return -1;
	return dis[T];
}
int main(){
	n=read(),m=read();
	for(int i=1;i<=n;i++)for(int j=1;j<=m;j++)a[i][j]=(getc()=='#');
	for(int i=1;i<=n;i++)for(int j=1;j<=m;j++)if(!a[i][j]){
		if((j==1)||a[i][j-1])t[i][j]=id(i,j);
		else t[i][j]=t[i][j-1];
	}
	for(int i=1;i<=n;i++)for(int j=1;j<=n;j++)if(t[i][j])add(id(i,j),t[i][j],1),t[i][j]=0;	
	for(int i=1;i<=n;i++)for(int j=m;j;j--)if(!a[i][j]){
		if((j==m)||a[i][j+1])t[i][j]=id(i,j);
		else t[i][j]=t[i][j+1];
	}
	for(int i=1;i<=n;i++)for(int j=1;j<=n;j++)if(t[i][j])add(id(i,j),t[i][j],1),t[i][j]=0;
	for(int j=1;j<=m;j++)for(int i=1;i<=n;i++)if(!a[i][j]){
		if((i==1)||a[i-1][j])t[i][j]=id(i,j);
		else t[i][j]=t[i-1][j];
	}
	for(int i=1;i<=n;i++)for(int j=1;j<=n;j++)if(t[i][j])add(id(i,j),t[i][j],1),t[i][j]=0;
	for(int j=1;j<=m;j++)for(int i=n;i;i--)if(!a[i][j]){
		if((i==n)||a[i+1][j])t[i][j]=id(i,j);
		else t[i][j]=t[i+1][j];
	}
	for(int i=1;i<=n;i++)for(int j=1;j<=n;j++)if(t[i][j])add(id(i,j),t[i][j],1),t[i][j]=0;
	int dx[]={1,0,-1,0};
	int dy[]={0,1,0,-1};
	for(int i=1;i<=n;i++)for(int j=1;j<=m;j++)if(!a[i][j])for(int k=0;k<4;k++){
		int ni=i+dx[k],nj=j+dy[k];
		if((1<=ni&&ni<=n)&&(1<=nj&&nj<=m)&&(!a[ni][nj]))add(id(i,j),id(ni,nj),2);
	}
	int sx=read(),sy=read(); s=id(sx,sy);
	int ex=read(),ey=read(); T=id(ex,ey);
	printf("%d\n",dijkstra());
}
```
