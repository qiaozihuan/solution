### 题目大意：

给定一个 $n \times m$ 大小的有障碍的矩阵，求满足以下条件的路径的最大条数：

- 从左上角出发，到右下角结束，且只能向右或向下走，不能走障碍。
- 路径两两不相交。
- 两条路径之间必然有洞。

### 分析：

前两条约束比较好理解，但是第三条就比较需要注意力了。

:::info[为什么第三条约束与题目中的“路径不同”等价]
考虑两条路径，它们若要不同，一定存在对于某一行的一个洞，一条路径在这个洞的左侧，另一个在这个洞的右侧。所以新的约束条件的必要性显然。

至于充分性，依旧是考虑两条不同的路径，有至少一个在这两条路径之间的洞。那么对于这些洞的其中一个，考虑这个洞所在的那一行，两条路径必然在这个洞的两侧。所以新的约束条件的充分性显然。

所以第三条新约束是题目中“路径不同”这个条件的充要条件。证毕。
:::

接下来是计数。可以先把所有本来就不可达的位置标记为障碍，显然新图与原图在答案方面等价。然后计算不在边界上的障碍的八联通块的个数加一就是答案。

正确性？考虑两个洞，如果它们不是八联通的，那么一定存在一条路径可以从他们中间穿过。所以对于每一条路径，它可以穿过任意两个障碍的八联通块中间。设障碍的八联通块的个数是 $n$，答案就是的数量 $n-1+2$，即 $n+1$（因为 $n$ 个块有 $n-1$ 个空，但是路径也可以在所有障碍的八联通块的左上角或右下角，即不穿过两个障碍的八联通块中间，所以最后答案是 $n-1+2$）。

然后考虑边界情况。边界上障碍的八联通块显然是不可以被计数的，因为路径不可以超出边界，而且超出边界的路径显然不合法，比如产生了向上（向左）的路径，或者无法到达终点。总之，边界的障碍八联通块无论怎么考虑都是不合法的，不可以进行计数。

比如下图的两条红色的路径，显然不合法。左侧红色的那条产生了向左的非法步骤，而右侧红色的那条无法到达终点。所以这张图的答案是 $2$。

~~（图好丑）~~

![](https://cdn.luogu.com.cn/upload/image_hosting/cawy44av.webp)

### 代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
inline int read(){int f=1,x=0;char ch=getchar();while(ch<'0'||ch>'9'){if(ch=='-') f=-1;ch=getchar();}while(ch>='0'&&ch<='9'){x=(x<<1)+(x<<3)+(ch^48);ch=getchar();}return f*x;}
inline void write(int x){if(x<0){putchar('-');x=-x;}if(x>9) write(x/10);putchar(x%10+'0');}
const int N=2005;
int n,m,tot=0,vis[N][N],dx[10]={0,-1,0,1,0,-1,1,1,-1},dy[10]={0,0,1,0,-1,1,1,-1,-1};
bool vis2[N][N],a[N][N],vis3[N*N];
char c;
queue<pair<int,int>> q;
void bfs(int xxx,int yyy){
	vis[xxx][yyy]=tot;
	q.push({xxx,yyy});
	while(q.size()){
		int x=q.front().first,y=q.front().second;
		q.pop();
		for(int i=1;i<=8;++i){
			int xx=x+dx[i],yy=y+dy[i];
			if(xx>n||xx<1||yy>m||yy<1||a[xx][yy]==1||vis[xx][yy]) continue;
			vis[xx][yy]=tot;
			q.push({xx,yy});
		}
	}
}
signed main(){
	n=read(),m=read();
	for(int i=1;i<=n;++i){
		for(int j=1;j<=m;++j){
			cin>>c;
			a[i][j]=(c=='.'?1:0);
		}
	}
	vis[1][0]=1;
	for(int i=1;i<=n;++i){
		for(int j=1;j<=m;++j){
			if(a[i][j]) vis[i][j]=(vis[i-1][j]|vis[i][j-1]);
		}
	}
	vis2[n+1][m]=1;
	for(int i=n;i>=1;--i){
		for(int j=m;j>=1;--j){
			if(a[i][j]) vis2[i][j]=(vis2[i+1][j]|vis2[i][j+1]);
		}
	}
	for(int i=1;i<=n;++i){
		for(int j=1;j<=m;++j){
			vis[i][j]&=vis2[i][j];
			if(!vis[i][j]) a[i][j]=0;
		}
	}
	memset(vis,0,sizeof vis);
	for(int i=1;i<=n;++i){
		for(int j=1;j<=m;++j){
			if(a[i][j]||vis[i][j]) continue;
			++tot;
			bfs(i,j);
		}
	}
	tot++;
	for(int i=1;i<=n;++i){
		if(vis[i][1]){
			if(vis3[vis[i][1]]) continue;
			vis3[vis[i][1]]=1;
			tot--;
		}
		if(vis[i][m]){
			if(vis3[vis[i][m]]) continue;
			vis3[vis[i][m]]=1;
			tot--;
		}
	}
	for(int i=1;i<=m;++i){
		if(vis[1][i]){
			if(vis3[vis[1][i]]) continue;
			vis3[vis[1][i]]=1;
			tot--;
		}
		if(vis[n][i]){
			if(vis3[vis[n][i]]) continue;
			vis3[vis[n][i]]=1;
			tot--;
		}
	}
	if(a[n][m]==1) write(tot);
	else write(0);
	return 0;
}
```
