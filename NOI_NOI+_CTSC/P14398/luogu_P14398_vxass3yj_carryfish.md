模拟赛想到性质了但是没时间了，悲。

# 题意：

有一个图，你可以把一些完全角落的三角形抠出来，或者如果一个方格的其中一个三角形被扣了出来，你可以抠出来另一个，求对于每个方格，你把里面两个全抠了的最少用方格数。

# 思路：

其实这道题原先是想歪了的，但是后面想回来并且利用原先的性质去做了。

首先我们可以看到，对于某个三角形，他存在两种取得方式：

+ 把与他同个格子的另一个三角形取了
+ 把与他相邻的其他格子的三角形取完

那么他们之间的关系就存在了依赖！

那么依赖关系我们有一种常见的方法不是吗？没错，就是拓扑。

考虑把依赖关系填进图里面，那么这张图就是一张有向图，如果有环就代表这一片都坏了，没环就跑 DAG。

但是这种做法复杂度还是有点肥，考虑优化。

以上做法的问题主要都是出在每次遍历都要重新建边，导致复杂度会炸。

我们考虑优化。

然后我们尝试寻找性质，然后我们发现，介于依赖性，答案是具有传递性的。

那么我们利用一下这个传递性，做题即可。

::::success[AC code]
```cpp
#include <bits/stdc++.h>
using namespace std;
const int N=405;
const int INF=1e8;
int n,m;
char s[N][N];
int L[N][N],R[N][N];
int vis[N][N],tmp;
int dfs(int x,int y,int typ){
	if(x<1||x>n||y<1||y>m)return 0;
	if(vis[x][y]==-1)return INF;
	if(vis[x][y]==1)return 0;
	vis[x][y]=-1;
	int ret=2;
	if(typ==0){
		if(s[x][y]=='N'){
			ret+=dfs(x,y-1,0);
			ret+=dfs(x+1,y,s[x+1][y]=='N'?0:1);
		}else{
			ret+=dfs(x,y-1,0);
			ret+=dfs(x-1,y,s[x-1][y]=='N'?1:0);
		}
	}else{
		if(s[x][y]=='N'){
			ret+=dfs(x,y+1,1);
			ret+=dfs(x-1,y,s[x-1][y]=='N'?1:0);
		}else{
			ret+=dfs(x,y+1,1);
			ret+=dfs(x+1,y,s[x+1][y]=='N'?0:1);
		}
	}
	if(ret>=INF){
		ret=INF;
	}else{
		vis[x][y]=1;
	}
	return ret;
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(nullptr);
	cin>>n>>m;
	for(int i=1;i<=n;++i){
		cin>>(s[i]+1);
	}
	for(int i=1;i<=n;++i){
		memset(vis,0,sizeof(vis));
		for(int j=1;j<=m;++j){
			L[i][j]=L[i][j-1]+dfs(i,j,0);
			if(L[i][j]>INF)L[i][j]=INF;
		}
		memset(vis,0,sizeof(vis));
		for(int j=m;j>=1;--j){
			R[i][j]=R[i][j+1]+dfs(i,j,1);
			if(R[i][j]>INF)R[i][j]=INF;
		}
		for(int j=1;j<=m;++j){
			int ans=min(L[i][j],R[i][j]);
			if(ans>=INF)cout<<-1;
			else cout<<ans;
			cout<<(j==m?'\n':' ');
		}
	}
	return 0;
}
```
::::
