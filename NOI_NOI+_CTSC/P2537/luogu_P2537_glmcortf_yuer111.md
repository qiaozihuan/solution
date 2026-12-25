[题目传送门](https://www.luogu.com.cn/problem/P2537)

### 题目大意

给你几个正方形的坐标，求从机器人到矿石最少需要经过多少次正方形边界。

## solution

在一个图上，从一个点到另一个点的最小代价，这很容易让人想到**最短路**。只需要把磁场边缘的边标记为 $1$，非磁场边缘标记为 $0$，然后跑 0-1 BFS 就可以了。

但是我们发现，磁场坐标的范围 $1<SX,SY,TX,TY<10000$ 太大了，显然不能直接扫描（这里和[这道题](https://www.luogu.com.cn/problem/P1884)有点像）。

仔细观察发现，其实磁场边缘是唯一产生代价的位置，因此我们只需要关注所有磁场的四条边界坐标 $(x,x+c,y,y+c)$ 和起点终点的坐标即可。

**离散化**以上坐标，将离散化后的坐标分为两类：

- 水平边：网格行之间的分隔线（对应磁场的左 / 右边界）。
- 垂直边：网格列之间的分隔线（对应磁场的下 / 上边界）。

然后遍历所有网格边，标记哪些边是磁场的边缘（穿越这些边需要代价）。最后 BFS 就可以啦。

## code

```cpp
#include<bits/stdc++.h>
using namespace std;

const int N=205;
struct node{
	int x,y,c;
}sq[N];
int n, sx, sy, tx, ty;
int x[N], y[N], cntx, cnty;
int h[N][N], v[N][N];          // h[i][j]：水平边(i,j)是否为磁场边缘（1是/0否）；v[i][j]：垂直边(i,j)是否为磁场边缘
int d[N][N];                   // d[i][j]：起点到离散化网格(i,j)的最少穿越次数（初始为无穷大）
int dx[]={-1,1,0,0}; 
int dy[]={0,0,-1,1};

void deal(){
	for(int i=1;i<cntx;i++){
		for(int j=1;j<cnty;j++){
			// 检查当前水平边是否属于某个磁场的边缘
			for(int k=1;k<=n;k++){
				int rx = sq[k].x + sq[k].c;
				int ry = sq[k].y + sq[k].c;
				// 判断1：当前水平边是否是磁场k的左边界（x[i+1]=sq[k].x）或右边界（x[i+1]=rx）
				bool is_edge = (x[i+1] == sq[k].x) || (x[i+1] == rx);
				// 判断2：当前水平边的y范围是否落在磁场k的y范围内
				bool in_y_range = (y[j] >= sq[k].y) && (y[j+1] <= ry);
				if(is_edge && in_y_range){
					h[i][j] = 1;
					break; 
				}
			}
		}
	}

	for(int i=1;i<=cntx;i++){
		for(int j=1;j<cnty;j++){
			for(int k=1;k<=n;k++){
				int rx = sq[k].x + sq[k].c;
				int ry = sq[k].y + sq[k].c;
				// 判断1：当前垂直边是否是磁场k的下边界（y[j+1]=sq[k].y）或上边界（y[j+1]=ry）
				bool is_edge = (y[j+1] == sq[k].y) || (y[j+1] == ry);
				// 判断2：当前垂直边的x范围是否落在磁场k的x范围内
				bool in_x_range = (x[i] >= sq[k].x) && (x[i+1] <= rx);
				if(is_edge && in_x_range){
					v[i][j] = 1; 
					break; 
				}
			}
		}
	}
}

int find_pos(int *arr, int len, int val) {
	return lower_bound(arr+1, arr+len+1, val) - arr;
}

void bfs(int bx, int by, int ex, int ey){
	memset(d, 0x3f, sizeof(d));
	d[bx][by] = 0; 
	deque<pair<int,int>> dq;
	dq.push_back({bx, by}); 
	
	while(!dq.empty()){
		int xx = dq.front().first;
		int yy = dq.front().second;
		dq.pop_front();
		if(xx == ex && yy == ey){
			cout << d[xx][yy] << endl;
			return;
		}
		for(int i=0;i<4;i++){
			int nx = xx + dx[i];
			int ny = yy + dy[i];
			if(nx < 1 || nx >= cntx || ny < 1 || ny >= cnty)
				continue;
			
			int cost = 0;
			if(i == 0)      cost = h[nx][ny];
			else if(i == 1) cost = h[xx][yy];
			else if(i == 2) cost = v[nx][ny];
			else if(i == 3) cost = v[xx][yy];
			if(d[nx][ny] > d[xx][yy] + cost){
				d[nx][ny] = d[xx][yy] + cost;
				if(cost == 0) dq.push_front({nx, ny});
				else          dq.push_back({nx, ny});
			}
		}
	}
}

int main(){
	cin >> n; 
	x[++cntx] = 0; x[++cntx] = 10000;
	y[++cnty] = 0; y[++cnty] = 10000;
	for(int i=1;i<=n;i++){
		cin >> sq[i].x >> sq[i].y >> sq[i].c;
		int rx = sq[i].x + sq[i].c;
		int ry = sq[i].y + sq[i].c; 

		x[++cntx] = sq[i].x;
		x[++cntx] = rx;

		y[++cnty] = sq[i].y;
		y[++cnty] = ry;
	}
	cin >> sx >> sy >> tx >> ty;
	x[++cntx] = sx; x[++cntx] = tx;
	y[++cnty] = sy; y[++cnty] = ty;

	sort(x+1, x+cntx+1);
	sort(y+1, y+cnty+1);
	cntx = unique(x+1, x+cntx+1) - x - 1;
	cnty = unique(y+1, y+cnty+1) - y - 1;

	deal();

	int bx = find_pos(x, cntx, sx); 
	int by = find_pos(y, cnty, sy);
	int ex = find_pos(x, cntx, tx);
	int ey = find_pos(y, cnty, ty); 

	bfs(bx, by, ex, ey);
	
	return 0;
}
```

完结，撒花。
