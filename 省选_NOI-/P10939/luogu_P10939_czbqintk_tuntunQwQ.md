前置知识：匈牙利算法求二分图的最大匹配。

因为骑士按照“日”字攻击，所以我们可以将棋盘染色成黑白，并且使得能互相攻击的骑士一定一个在黑格，一个在白格。这样，所在格子颜色相同的骑士不能相互攻击。我们将能相互攻击的位置连边，构成一个二分图。

“日”字的两端要么是列数相差 $2$，行数相差 $1$；要么是列数相差 $1$，行数相差 $2$。考虑将所有的行数 $+$ 列数为偶数的格子染上白色，其余染上黑色，如下图：

![](https://cdn.luogu.com.cn/upload/image_hosting/fd2xdimj.png)

为什么这样染色可以使得能互相攻击的骑士一定一个在黑格一个在白格呢？设一个骑士在第 $i$ 行第 $j$ 列，则它能攻击的骑士只有可能在以下八个位置：

第 $i+2$ 行第 $j-1$ 列、第 $i+2$ 行第 $j+1$ 列、第 $i-2$ 行第 $j-1$ 列、第 $i-2$ 行第 $j+1$ 列、第 $i+1$ 行第 $j-2$ 列、第 $i+1$ 行第 $j+2$ 列、第 $i-1$ 行第 $j-2$ 列、第 $i-1$ 行第 $j+2$ 列。

我们发现，以上八个位置的行数 $+$ 列数均为 $i+j+1$、$i+j-1$、$i+j+3$ 或 $i+j-3$，故这些位置的行数+列数与第 $i$ 行第 $j$ 列的骑士的行数 $+$ 列数奇偶性不同，所以它们所在的格子一定颜色不同。

这样，我们将每个可以放置骑士的白色位置与它能攻击到的所有可以放置骑士的位置连边。这道题要求最多能放多少个不能互相攻击的骑士，因为连过边的两个点能互相攻击，所以我们求二分图的最大独立集（最大独立集 $=$ 图上点数 $-$ 最大匹配数）即可。

代码如下，可供参考：

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=2e4+10,M=8e4+10;
int n,m,t,e[M],nxt[M],h[N],idx,cnt,match[N];bool vis[N],f[105][105];
void add(int a,int b){
	e[++idx]=b,nxt[idx]=h[a],h[a]=idx;
}
bool find(int u){
	for(int i=h[u];i;i=nxt[i]){
		int v=e[i];
		if(!vis[v]){
			vis[v]=1;
			if(match[v]==0||find(match[v])){
				match[v]=u;
				return true;	
			}
		}
	}
	return false;
}
int main(){
	cin>>n>>m>>t;
	int cnt=n*m;
	for(int i=1;i<=t;i++){
		int x,y;
		cin>>x>>y;
		if(!f[x][y])cnt--;
		f[x][y]=1;
	}
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			if(i%2==j%2&&f[i][j]==0){
				if(i-2>=1&&j-1>=1&&f[i-2][j-1]==0)add(i*m+j,(i-2)*m+j-1);
				if(i+2<=n&&j-1>=1&&f[i+2][j-1]==0)add(i*m+j,(i+2)*m+j-1);
				if(i-2>=1&&j+1<=m&&f[i-2][j+1]==0)add(i*m+j,(i-2)*m+j+1);
				if(i+2<=n&&j+1<=m&&f[i+2][j+1]==0)add(i*m+j,(i+2)*m+j+1);
				if(i+1<=n&&j+2<=m&&f[i+1][j+2]==0)add(i*m+j,(i+1)*m+j+2);
				if(i-1>=1&&j+2<=m&&f[i-1][j+2]==0)add(i*m+j,(i-1)*m+j+2);
				if(i+1<=n&&j-2>=1&&f[i+1][j-2]==0)add(i*m+j,(i+1)*m+j-2);
				if(i-1>=1&&j-2>=1&&f[i-1][j-2]==0)add(i*m+j,(i-1)*m+j-2);
			}
		}
	}
	int ans=0;
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			if(i%2==j%2&&f[i][j]==0){
				memset(vis,0,sizeof vis);
				if(find(i*m+j))ans++;
			}
		}
	}
	cout<<cnt-ans;
	return 0;
}
```
