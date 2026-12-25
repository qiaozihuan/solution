### [P3882 [JLOI2008] 将军](https://www.luogu.com.cn/problem/P3882)

 本题只能说是一道**二分图**水题。
 

------------

 整道题主要分两步走：
 
 - **预处理**出，能放 bishop 的地方（此处分为两类）。
 1. $(x,y)$ 这个节点不能被其它棋子攻击到。
 2. $(x,y)$ 这个节点放 bishop 攻击不到其他棋子（蒟蒻被这个卡了好久，**仔细审题**）。

 - **二分图最大匹配**（匈牙利算法）。
 
 1. 左斜线形如 `/`，右斜线形如 `\`。将这两类进行匹配。如何处理这两组。请读者自行思考。
 
 附上参考代码：
 ```cpp
#include<bits/stdc++.h>
using namespace std;
#define N 1030
#define re register
#define il inline
#define ll long long
il int read(){
    int x=0,f=1;char ch=getchar();
    while(ch<'0'||ch>'9'){if(ch=='-') f=-1; ch=getchar();}
    while(ch>='0'&&ch<='9'){x=x*10+ch-48; ch=getchar();}
    return x*f;
}
il void write(int x){
	if(x<0) putchar('-'),x=-x;
	if(x>9) write(x/10);
	putchar(x%10+'0');
}
int n,m,ans;
char mp[N][N];
int use[N][N];
int dx[8]={ 0, 0, 1,-1, 1, 1,-1,-1};
int dy[8]={ 1,-1, 0, 0, 1,-1, 1,-1};
int kx[8]={ 1, 1, 2, 2,-1,-1,-2,-2};
int ky[8]={ 2,-2, 1,-1, 2,-2, 1,-2};
bool check(int x,int y){
	return (1<=x&&x<=n && 1<=y&&y<=m && use[x][y]!=2);
}
il void bishop(int x,int y){
	int tx,ty;
	for(re int i=4;i<8;i++){
		tx=x+dx[i]; ty=y+dy[i];
		while(check(tx,ty))
			use[tx][ty]=1,tx+=dx[i],ty+=dy[i];
	}
}
il void king(int x,int y){
	int tx,ty;
	for(re int i=0;i<8;i++){
		tx=x+dx[i],ty=y+dy[i];
		if(check(tx,ty))
			use[tx][ty]=1;
	}
}
il void knight(int x,int y){
	int tx,ty;
	for(re int i=0;i<8;i++){
		tx=x+kx[i]; ty=y+ky[i];
		if(check(tx,ty))
			use[tx][ty]=1;
	}
}
il void pawn(int x,int y){
	int tx,ty;
	tx=x+1; ty=y-1;
	if(check(tx,ty)) use[tx][ty]=1;
	tx=x+1; ty=y+1;
	if(check(tx,ty)) use[tx][ty]=1;
}
il void rook(int x,int y){
	int tx,ty;
	for(re int i=0;i<4;i++){
		tx=x+dx[i]; ty=y+dy[i];
		while(check(tx,ty))
			use[tx][ty]=1,tx+=dx[i],ty+=dy[i];
	}
}
il void queen(int x,int y){
	bishop(x,y);
	rook(x,y);
}
il void init(){
	n=read(); m=read();
	for(re int i=1;i<=n;i++){
		for(re int j=1;j<=m;j++){
			cin>>mp[i][j];
			if(mp[i][j]!='.') use[i][j]=2;
		}
	}
}
il void pre(){
	for(re int i=1;i<=n;i++){
		for(re int j=1;j<=m;j++){
			if(mp[i][j]=='.') continue;
			bishop(i,j);
			switch(mp[i][j]){
				case 'B':bishop(i,j);break;
				case 'K':king(i,j);  break;
				case 'N':knight(i,j);break;
				case 'P':pawn(i,j);  break;
				case 'Q':queen(i,j); break;
				case 'R':rook(i,j);  break;
			}
		}
	}
}
struct node{
	int v,nxt;
}edge[N*N];
int head[N<<1],cnt;
il void add(int u,int v){
	edge[++cnt]=node{v,head[u]};
	head[u]=cnt;
}
il void build(){
	for(re int i=1;i<=n;i++)
		for(re int j=1;j<=m;j++)
			if(!use[i][j])
				add(j-i+n,i+j+m+n-1);
}
int vis[N<<2];
int link[N<<2];
il bool dfs(int u,int id){
	for(re int i=head[u];i;i=edge[i].nxt){
		int v=edge[i].v;
		if(vis[v]!=id){
			vis[v]=id;
			if(!link[v]||dfs(link[v],id)){
				link[v]=u;
				return 1;
			}
		}
	}
	return 0;
}
il void solve(){
	for(re int i=1;i<=m+n-1;i++)
		if(dfs(i,i))
			ans++;
	write(ans);putchar('\n');
}
int main(){
	init();
	pre();
	build();
	solve();
	return 0;
}
```
