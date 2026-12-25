## 思路

借鉴国际象棋棋盘的样式，我们将 $N \times M$ 的棋盘黑白染色，变成如下图：

![](https://cdn.luogu.com.cn/upload/image_hosting/dbgtwg9j.png)

先不考虑不能放置的位置，假设在这个棋盘中间白色格子有一个骑士，它的攻击范围如下图：

![](https://cdn.luogu.com.cn/upload/image_hosting/l8tlkx1n.png)

可以发现攻击到的格点即白星所标处都是黑色格子，所以得出一个点的攻击点均与其异色。由颜色计算公式 `x+y&1` 易证。

给每个格子编号，容易想到将白色的格子按编号放在一边，黑色放在一边。对于每个可以放置的格子，与对面颜色的攻击点连边，构成一个二分图，然后跑匈牙利算法求最大匹配。

但是你会发现这道题的答案不是最大匹配数。我们要求的是最多能放的骑士数量，即最大独立集，它等于总点数减最小点覆盖。而在二分图中，最小点覆盖等于最大匹配数，求解完成。复杂度是匈牙利的 $O(n^3)$。

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
const int NN=205;
const int N=NN*NN*4;
int n,m;
int x,y;
int h[N],v[N],nt[N],cnt;
void add(int x,int y){//链式前向星
	v[++cnt]=y;
	nt[cnt]=h[x];
	h[x]=cnt;
}
bool vis[N];
int used[N];
bool dfs(int x){//匈牙利板子
	int y;
	for(int i=h[x];i;i=nt[i]){
		y=v[i];
		if(vis[y]) continue;
		vis[y]=1;
		if(!used[y]||dfs(used[y])) {
			used[y]=x;
			return 1;
		}
	}return 0;
}
bool u[NN][NN];
int dx[]={-2,-2,-1,-1,1,1,2,2};
int dy[]={-1,1,-2,2,-2,2,-1,1};//攻击点
int ans;//最大点覆盖
int t;
int main(){
	scanf("%d%d%d",&n,&m,&t);
	for(int i=1;i<=t;i++) {
		scanf("%d%d",&x,&y);
		u[x][y]=1;//不能放
	}
	int nx,ny,tx,ty;
	for(int i=1;i<=n;i++)
		for(int j=1;j<=m;j++){
		if(u[i][j]) continue;
		tx=(i-1)*m+j;
		for(int k=0;k<8;k++){//向八个攻击点建边
			nx=i+dx[k],ny=j+dy[k];
			if(nx<1||nx>n||ny<1||ny>m) continue;
			if(u[nx][ny]) continue;
			if(nx+ny&1){
				ty=(nx-1)*m+ny;
				add(tx,ty);
			}
		}
	}
	for(int i=1;i<=n*m;i++){
		memset(vis,0,sizeof(vis));
		if(dfs(i)) ans++;
	}
	cout<<n*m-ans-t; 
	//总数-不能放-最小点覆盖
}
```
