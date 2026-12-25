~~为什么这么简单的题没有场切？~~

我们定义点为好点，当且仅当满足以下条件。

1. 该点没有摆放家具。
2. 该点可以通过没有摆放家具的点抵达终点 $(n,m)$。
3. 起点 $(1,1)$ 可以抵达。
4. **该点没有超过边界。**
5. 特别地，如果该房间布置是好的，则 $(1,1)$ 与 $(n,m)$ 一定是好点。

然后我们观察到，一条只会向下与向右的路径中，一定会经过每条形如 $i+j=d,d=1,2\dots,n+m$ 恰好一次。

于是我们猜测，一个点 $(x,y)$ 可以摆放家具，当且仅当 $i+j=(x+y)$ 有大于 $2$ 个好点，或者点 $(x,y)$ 不是好点。通过好点的定义简单思考即可得到该结论。

那修改后，如何动态清除好点呢？

一个点，当左边与上边都不是好点，或者当右边与下边都不是好点时，这个点不是好点，因为这个点已经不能从起点到达或抵达终点了。使用 dfs 标记即可。

因为每个点只会被取消标记好点 1 次，所以总复杂度 $\Theta(N \times M+Q)$ 可以通过。

::::success[关键代码]
```cpp
int cnt[2005];//好点大小
bool die[1005][1005];//非好点
int n,m;
void initialize(int N,int M){
	n=N;m=M;
	for(int i=1;i<=n;i++)for(int j=1;j<=m;j++)cnt[i+j]++;
  //注意定义 4
	for(int i=1;i<=n;i++)die[i][0]=die[i][m+1]=1; 
	for(int j=1;j<=m;j++)die[0][j]=die[n+1][j]=1;
}
void dfs(int x,int y){
	if(die[x][y])return;
    if(x==1&&y==1)return;
    if(x==n&&y==m)return;
	if(die[x+1][y]&&die[x][y+1])cnt[x+y]--,die[x][y]=1;
	if(die[x-1][y]&&die[x][y-1])cnt[x+y]--,die[x][y]=1;
	if(die[x][y]){
		dfs(x+1,y);
		dfs(x,y+1);
		dfs(x-1,y);
		dfs(x,y-1);
	}
}
bool insert(int x,int y){
	if(die[x][y])return 1;
	if(cnt[x+y]==1)return 0;
	cnt[x+y]--;
	die[x][y]=1;
	dfs(x+1,y);
	dfs(x,y+1);
	dfs(x-1,y);
	dfs(x,y-1);
	return 1;
}
```
::::
