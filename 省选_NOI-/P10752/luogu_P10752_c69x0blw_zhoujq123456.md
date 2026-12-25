## 分析
根据**子任务 $1$** 的可以发现，**子任务 $1$** 中答案个数即为 **#** 的个数 $-1$ ，那么可以想到联想到正解即为：求出不可能走到的点，求图中不能走到的点的连通块个数，再减一，但要注意，联通块在边上的时候，那么就有了一个小巧思：将边上一圈做为一个连通块，然后答案即为连通块个数。
## 例
$n=6,m=6$
### 图
```
. . . . . .
. . . . . .
. . . # . .
. . . . . .
. # . . . .
. . . # . .
```
第一步从 $(1,1)$ 搜到 $(n,m)$ 将搜到的位置进行标记。
![无标题-2026-10-06-1835.png](https://cdn.luogu.com.cn/upload/image_hosting/zb24w8ae.webp)
再从 $(n,m)$ 到搜一遍并进行标记。
![无标题-2026-10-06-1835111.png](https://cdn.luogu.com.cn/upload/image_hosting/i2n5hwxh.webp)
最后找出公共位置。
![无标题-2026-10-06-1835222.png](https://cdn.luogu.com.cn/upload/image_hosting/yyegiqvn.webp)
将不是两边都能走到的位置求连通块。
![无标题-2026-10-06-1835333.png](https://cdn.luogu.com.cn/upload/image_hosting/nyp3wz68.webp)
共两块，即为答案。
解释：不能只搜一遍的原因是有可能这个例子中的情况，反着走走不到但正着走可以，所以这之间的缝不是一种答案，但如果不走两边，会算成两个连通块，答案会错误。
## AC代码
```cpp
#include<bits/stdc++.h>
using namespace std;
int dx[3]={0,1,0};
int dy[3]={0,0,1};
int n,m;
int a[2005][2005];
int cnt[2005][2005];
bool f1[2005][2005];
int dx1[9]={0,0,1,0,-1,1,-1,1,-1};
int dy1[9]={0,1,0,-1,0,-1,1,1,-1};
int spo(char x){
	return (x=='#')?0:1;
}
bool vis[2005][2005];
void bfs(){
	queue<int>qx;
	queue<int>qy;
	qx.push(1);
	qy.push(1);
	f1[1][1]=1;
	cnt[1][1]=1;
	while(!qx.empty()){
		int x=qx.front();
		int y=qy.front();
		qx.pop();
		qy.pop();
		for(int i=1;i<=2;++i){
			int xx=x+dx[i];
			int yy=y+dy[i];
			if(xx<=n&&yy<=m&&f1[xx][yy]==0&&a[xx][yy]==1){
				qx.push(xx);
				qy.push(yy);
				f1[xx][yy]=1;
				cnt[xx][yy]++;
			}
		}
	}
	memset(f1,0,sizeof f1);
	while(!qx.empty()){
		qx.pop();
		qy.pop();
	}
	qx.push(n);
	qy.push(m);
	cnt[n][m]++;
	f1[n][m]=1;
	while(!qx.empty()){
		int x=qx.front();
		int y=qy.front();
		qx.pop();
		qy.pop();
		for(int i=1;i<=2;++i){
			int xx=x-dx[i];
			int yy=y-dy[i];
			if(xx>=1&&yy>=1&&!f1[xx][yy]&&a[xx][yy]==1){
				qx.push(xx);
				qy.push(yy);
				f1[xx][yy]=1;
				cnt[xx][yy]++;
			}
		}
	}
	return ;
}
void dfs(int x,int y){
	for(int i=1;i<=8;++i){
		int xx=x+dx1[i];
		int yy=y+dy1[i];
		if(xx<0||x>n+1||yy<0||yy>m+1||vis[xx][yy]==1||cnt[xx][yy]==2){
		}
		else{
			vis[xx][yy]=1;
			dfs(xx,yy);
		}
	}
	return ;
}
int main(){
	cin>>n>>m;
	for(int i=1;i<=n;++i){
		for(int j=1;j<=m;++j){
			char x;
			cin>>x;
			a[i][j]=spo(x);
		}
	}
	bfs();
	int ans=0;
	for(int i=0;i<=n;++i){
		for(int j=0;j<=m;++j){
			if(cnt[i][j]!=2&&vis[i][j]==0){
				ans++;
				vis[i][j]=1;
				dfs(i,j);
			}
		}
	}
    if(cnt[1][1]!=2){
        cout<<0;
    }
    else{
        cout<<ans;
    }
	return 0;
}
```
