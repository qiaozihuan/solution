# 题面描述

[$Link$](https://www.luogu.com.cn/problem/P3882)

给定一个大小为 $n \times m$ 的国际象棋棋盘，棋盘上摆有部分棋子（包括国王、王后、教主、骑士、车、步兵），求至多可以在空位上再摆放多少教主，使得它们与已有棋子互不攻击。

# 题目分析

大致思路是先读入图，计算出可以放置的区域，然后进行二分图匹配。

可以使用一个 $used$ 数组记录每个点的状态，若 $used[i][j]=0$ 则该点可放置教主，否则不行。为方便后文中皇后、车、教主的操作，定义当 $used[i][j]=2$ 时表示该点有棋子。

接下来考虑每种棋子：

- 国王或者骑士，可以定义一个方向数组，然后遍历八个方向记录能攻击到的区域；

- 步兵，记录一下能攻击到的斜向两个点 $(x+1,y-1)$ 和 $(x+1,y+1)$；

- 车，从该点向左、右、上、下四个方向延伸，记录途中的每个点，若碰到棋盘边界或已放置棋子（即 $used[i][j]=2$）则停止；

- 教主，将棋盘看作一个平面直角坐标系，设当前点为 $(x,y)$，则该棋能攻击到的区域为两个经过 $(x,y)$ 的一次函数 $y=x+b_{1}$、$y=-x+b_{2}$。我们可以求出 $b_{1}$、$b_{2}$，然后用类似车的方式向左上、左下、右上、右下四个方向延伸，记录途中的每个点即可；

- 皇后，攻击方式直接复合车和教主即可。

注意到题目要求为不能互相攻击，即放置的教主不能攻击到当前棋子，故对于每个棋子都要额外算一遍教主的攻击范围。

对于二分图建图，可以采用类似计算教主攻击范围的方法，计算出每个空位的 $b_{1}$、$b_{2}$，以 $(b_{1},b_{2})$ 为该点坐标在二分图两侧的 $b_{1}$、$b_{2}$ 之间连边。最后跑一遍二分图最大匹配即可。

其他细节见下方代码及注释：

~~（思路较暴力，故速度较慢qwq）~~

# 代码+注释

```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn=1e6+10;	// 自信乱开（bushi 
int n,m;
char mp[1111][1111];	// 存原图 
int used[1111][1111];	// 存储点的状态（为0表示能放置，为2表示该点有棋子） 

const int dirKing[8][2]={{1,1},{0,1},{-1,1},{1,0},{-1,0},{-1,-1},{0,-1},{1,-1}};	// 国王的方向数组 
inline void King(int x,int y){	// 国王 
	for(int i=0;i<8;i++){
		int dx=x+dirKing[i][0],dy=y+dirKing[i][1];
		if(dx<1||dx>n||dy<1||dy>m||used[dx][dy])continue;
		used[dx][dy]=1;
	}
}

const int dirKnight[8][2]={{1,2},{2,1},{-1,2},{2,-1},{-2,1},{1,-2},{-1,-2},{-2,-1}};// 骑士的方向数组 
inline void Knight(int x,int y){	// 骑士 
	for(int i=0;i<8;i++){
		int dx=x+dirKnight[i][0],dy=y+dirKnight[i][1];
		if(dx<1||dx>n||dy<1||dy>m||used[dx][dy])continue;
		used[dx][dy]=1;
	}
}

inline void Bishop(int x,int y){	// 教主 
	int b=y-x;	// y=x+b
	for(int i=x-1;i>0;i--){		// 左下 
		int j=i+b;
		if(j<1||j>m||used[i][j]==2)break;
		used[i][j]=1;
	}
	for(int i=x+1;i<=n;i++){	// 右上 
		int j=i+b;
		if(j<1||j>m||used[i][j]==2)break;
		used[i][j]=1;
	}
	b=x+y;	// y=-x+b
	for(int i=x-1;i>0;i--){		// 左上 
		int j=-i+b;
		if(j<1||j>m||used[i][j]==2)break;
		used[i][j]=1;
	}
	for(int i=x+1;i<=n;i++){	// 右下 
		int j=-i+b;
		if(j<1||j>m||used[i][j]==2)break;
		used[i][j]=1;
	}
}

inline void Rook(int x,int y){	// 车 
	for(int i=x-1;i>0;i--){		// 左 
		if(used[i][y]==2)break;
		used[i][y]=1;
	}
	for(int i=x+1;i<=n;i++){	// 右 
		if(used[i][y]==2)break;
		used[i][y]=1;
	}
	for(int i=y-1;i>0;i--){		// 上 
		if(used[x][i]==2)break;
		used[x][i]=1;
	}
	for(int i=y+1;i<=m;i++){	// 下 
		if(used[x][i]==2)break;
		used[x][i]=1;
	}
}

inline void Queen(int x,int y){	// 皇后 
	Bishop(x,y);
	Rook(x,y);	// 直接复合车与教主 
}

inline void Pawn(int x,int y){	// 步兵 
	int dx=x+1,dy=y-1;
	if(dx>1&&dx<=n&&dy>1&&dy<=m&&!used[dx][dy]){	// 左前方 
		used[dx][dy]=1;
	}
	dy=y+1;
	if(dx>1&&dx<=n&&dy>1&&dy<=m&&!used[dx][dy]){	// 右前方 
		used[dx][dy]=1;
	}
}

int head[maxn],ver[maxn],Next[maxn],tot=1;	// 前向星存图 
inline void addedge(int x,int y){
	ver[++tot]=y;
	Next[tot]=head[x];head[x]=tot;
}

int vis[maxn],match[maxn];	// 匈牙利算法 
inline bool dfs(int x,int id){
	for(int i=head[x];i;i=Next[i]){
		int y=ver[i];
		if(vis[y]!=id){
			vis[y]=id;
			if(!match[y]||dfs(match[y],id)){
				match[y]=x;
				return 1;
			}
		}
	}
	return 0;
}

signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	
	cin>>n>>m;
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			cin>>mp[i][j];
			if(mp[i][j]!='.')used[i][j]=2;	// 有棋子的区域记录为2 
		}
	}
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			char ch=mp[i][j];
			
			if(ch=='K'){	// 不能攻击摆放的教主 
				King(i,j);
			}else if(ch=='Q'){
				Queen(i,j);
			}else if(ch=='N'){
				Knight(i,j);
			}else if(ch=='R'){
				Rook(i,j);
			}else if(ch=='P'){
				Pawn(i,j);
			}
			
			if(ch!='.')Bishop(i,j);	// 不能被摆放的教主攻击 
		}
	}
	for(int i=1;i<=n;i++){	// 建图 
		for(int j=1;j<=m;j++){
			if(used[i][j]>0)continue;
			int b1=j-i+n,b2=i+j+(m+n-1);
			// 为防止建图错误与点冲突，这里统一将 b1+=n，b2+=(m+n-1) 
			addedge(b1,b2);
		}
	}
	int ans=0;
	for(int i=1;i<=m+n-1;i++){	// 匈牙利算法 
		if(dfs(i,i))ans++;
	}
	cout<<ans<<endl;
	return 0;
}
```
