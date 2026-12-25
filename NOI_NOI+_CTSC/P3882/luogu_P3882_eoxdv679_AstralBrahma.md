# 题解报告

这道题还是非常有难度的，而且细节很多。

考虑对每种棋子所能攻击到的范围进行标记，这些被标记上的点就是不可以放 bishop 的。

同时我们还应该注意一下，对于一个点如果不是空地，则代表此处不可以被攻击，也就是说，以这个点为中心的对角线也是不可以放置的，也需要标记。

最后我们就可以得到每一个点是否可以放置 bishop，由于每一个点只能放一个，而且其攻击方式是对角线，那么就考虑维护一个左斜的对角线和一个右斜的对角线的编号，然后以左斜对角线的编号向右斜的连边。

最后跑二分图最大匹配即可。

具体细节较多，看代码吧。

```cpp
#include<bits/stdc++.h>
using namespace std;

namespace yixing{
	const int INF=1010;
	int n,m,tem1[INF][INF],tem2[INF][INF],id1,id2;
	int dr_king[8][2]={{0,1},{1,0},{-1,0},{0,-1},{1,-1},{-1,1},{1,1},{-1,-1}};
	int dr_knight[8][2]={{-1,-2},{-2,-1},{-2,1},{-1,2},{1,-2},{2,-1},{1,2},{2,1}};
	int ans,link[INF*INF],vis[INF*INF];
	char gra[INF][INF];
	bool block[INF][INF];
	vector<int> mp[INF*INF];
	bool kuhn(int x,int tim){
		for (int t:mp[x]){
			if (vis[t]==tim)continue;
			vis[t]=tim;
			if (!link[t]||kuhn(link[t],tim)){
				link[t]=x;
				return 1;
			}
		}
		return 0;
	}
	inline void king(int x,int y){
		for (int i=0;i<8;i++){
			int tx=dr_king[i][0]+x,ty=dr_king[i][1]+y;
			if (tx>n||tx<1||ty>m||ty<1||gra[tx][ty]!='.')continue;
			block[tx][ty]=1;
		}
	}
	inline void queen(int x,int y){
		for (int i=x-1;i>=1&&gra[i][y]=='.';i--)block[i][y]=1;
		for (int i=x+1;i<=n&&gra[i][y]=='.';i++)block[i][y]=1;
		for (int j=y-1;j>=1&&gra[x][j]=='.';j--)block[x][j]=1;
		for (int j=y+1;j<=m&&gra[x][j]=='.';j++)block[x][j]=1;
		for (int i=1;x-i>=1&&y-i>=1&&gra[x-i][y-i]=='.';i++)block[x-i][y-i]=1;
		for (int i=1;x+i<=n&&y-i>=1&&gra[x+i][y-i]=='.';i++)block[x+i][y-i]=1;
		for (int i=1;x-i>=1&&y+i<=m&&gra[x-i][y+i]=='.';i++)block[x-i][y+i]=1;
		for (int i=1;x+i<=n&&y+i<=m&&gra[x+i][y+i]=='.';i++)block[x+i][y+i]=1;
	}
	inline void rook(int x,int y){
		for (int i=x-1;i>=1&&gra[i][y]=='.';i--)block[i][y]=1;
		for (int i=x+1;i<=n&&gra[i][y]=='.';i++)block[i][y]=1;
		for (int j=y-1;j>=1&&gra[x][j]=='.';j--)block[x][j]=1;
		for (int j=y+1;j<=m&&gra[x][j]=='.';j++)block[x][j]=1;
	}
	inline void knight(int x,int y){
		for (int i=0;i<8;i++){
			int tx=dr_knight[i][0]+x,ty=dr_knight[i][1]+y;
			if (tx>n||tx<1||ty>m||ty<1||gra[tx][ty]!='.')continue;
			block[tx][ty]=1;
		}
	}
	inline void pawn(int x,int y){
		if (x+1>n)return;
		if (y-1>=1)block[x+1][y-1]=1;
		if (y+1<=m)block[x+1][y+1]=1;
	}
	inline void bishop(int x,int y){
		for (int i=1;x-i>=1&&y-i>=1&&gra[x-i][y-i]=='.';i++)block[x-i][y-i]=1;
		for (int i=1;x+i<=n&&y-i>=1&&gra[x+i][y-i]=='.';i++)block[x+i][y-i]=1;
		for (int i=1;x-i>=1&&y+i<=m&&gra[x-i][y+i]=='.';i++)block[x-i][y+i]=1;
		for (int i=1;x+i<=n&&y+i<=m&&gra[x+i][y+i]=='.';i++)block[x+i][y+i]=1;
	}
	inline void divide(){
		for (int x=1;x<=n;x++){
			for (int y=1;y<=m;y++){
				if (gra[x][y]!='.')continue;
				if (gra[x-1][y-1]!='.')tem1[x][y]=++id1;	
				else tem1[x][y]=tem1[x-1][y-1];
			}
		}
		for (int x=1;x<=n;x++){
			for (int y=1;y<=m;y++){
				if (gra[x][y]!='.')continue;
				if (gra[x-1][y+1]!='.')tem2[x][y]=++id2;	
				else tem2[x][y]=tem2[x-1][y+1];
			}
		}
	}
	inline void Main(){
		cin>>n>>m;
		for (int i=1;i<=n;i++)for (int j=1;j<=m;j++)cin>>gra[i][j];
		for (int i=1;i<=n;i++){
			for (int j=1;j<=m;j++){
				if (gra[i][j]=='.')continue;
				bishop(i,j);//当前点有人，不可攻击
				if (gra[i][j]=='K')king(i,j);
				else if (gra[i][j]=='Q')queen(i,j);
				else if (gra[i][j]=='R')rook(i,j);
				else if (gra[i][j]=='N')knight(i,j);
				else if (gra[i][j]=='P')pawn(i,j);
			}
		}
		divide();
		for (int x=1;x<=n;x++){
			for (int y=1;y<=m;y++){
				if (gra[x][y]!='.'||block[x][y])continue;
				mp[tem1[x][y]].push_back(tem2[x][y]);
			}
		}
		for (int i=1;i<=id1;i++)if (kuhn(i,i))ans++;
		cout<<ans<<endl;
	}
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	yixing::Main();
	return 0;
}
```
