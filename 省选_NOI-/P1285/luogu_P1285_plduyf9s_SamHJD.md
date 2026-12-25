## [P1285 队员分组](https://www.luogu.com.cn/problem/P1285)

### 题意

给出一些认识关系，你要把 $n$ 个人分为两组，使得每一组内的人都互相认识，并且使两组人数相差最小，求分配方案，无解输出 `No solution`。

### 解法

首先判断无解情况，我们对关系图建立返图，即每个人和他不认识的人建边，这里是两人只要有一个人不认识另一个就建边。

题意中让我们分成两组，而根据上面的建边，我们要使每组内不能出现边，想到二分图。

我们要判别一张图是否为二分图，可以用染色的方法，当边 $(u,v)$ 中 $u,v$ 同色即不为二分图。注意这个关系图可能不是都连通的，跑完每个点才能判别是否为二分图。

```cpp
void dfs(int u,int col){
	c[u]=col;
	cntb[blo][col]++;//预处理dp
	v[blo][col].push_back(u);//预处理dp
	for(int i=1;i<=n;++i){
		if(!e[u][i]&&u!=i){
			if(c[u]==c[i]){//一条边同色
				printf("No solution");
				exit(0);
			}
			else if(!c[i]){//没有染色
				dfs(i,3-col);//col：1或2
			}
		}
	}
}
//------------
scanf("%d",&n);
for(int i=1;i<=n;++i){
	int x;scanf("%d",&x);
	while(x){
		e[i][x]=1;
		scanf("%d",&x);
	}
}
for(int i=1;i<=n;++i){
	for(int j=i+1;j<=n;++j) if(e[i][j]!=e[j][i]) e[i][j]=e[j][i]=0;
	//如果两人中有一人不认识另一个人，他们就不能在同一组里。
}
for(int i=1;i<=n;++i){
	if(!c[i]){//没有搜索到
		blo++;//连通块个数
		dfs(i,1);
	}
}
```
---

我们用二分图处理了每个连通块分出的两组，现在我们要将不同连通块的组合并，使得总和的差更小，考虑动态规划。

由于数据很小，我们可以直接定义 $f_{i,j}$ 为前 $i$ 个连通块能不能合出来 $j$ 个人的方案。

转移分两次，即考虑分别合并当前连通块的两个组。于是我们还要在 `dfs` 中记录一些量：

* $cntb_{block,1/2}$：在连通块 $block$ 内 $1/2$ 组的人数。

* $v_{block,1/2}$：在连通块 $block$ 内 $1/2$ 组的所有人编号。

于是可以得到转移：

$$f_{i,j}=f_{i-1,j-cntb_{i,1}}|f_{i-1,j-cntb_{i,2}}$$

题目要输出每一个人，于是我们还要记录 $f_{i,j}$ 是从哪个状态转移而来，最后倒序找回去输出即可。

### 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
const int M=200,N=1e5+10;
int e[M][M],cntb[N][4],n,vis[N],c[N],f[M*10][M*10],blo,ans;
int from[M*10][M*10],chos[M*10][M*10],t[N];
vector<int> v[N][4];
void dfs(int u,int col){
	c[u]=col;
	cntb[blo][col]++;
	v[blo][col].push_back(u);
	for(int i=1;i<=n;++i){
		if(!e[u][i]&&u!=i){
			if(c[u]==c[i]){
				printf("No solution");
				exit(0);
			}
			else if(!c[i]){
				dfs(i,3-col);
			}
		}
	}
}
int main(){
	scanf("%d",&n);
	for(int i=1;i<=n;++i){
		int x;scanf("%d",&x);
		while(x){
			e[i][x]=1;
			scanf("%d",&x);
		}
	}
	for(int i=1;i<=n;++i){
		for(int j=i+1;j<=n;++j) if(e[i][j]!=e[j][i]) e[i][j]=e[j][i]=0;
	}
	for(int i=1;i<=n;++i){
		if(!c[i]){
			blo++;
			dfs(i,1);
		}
	}	
	
	f[0][0]=1;
	for(int i=1;i<=blo;++i){
		for(int j=1;j<=n;++j){
			if(j>=cntb[i][1]&&f[i-1][j-cntb[i][1]]){
				f[i][j]=1;//dp数组 
				chos[i][j]=1;//选的哪个颜色 
				from[i][j]=j-cntb[i][1];//从f[i-1][什么]转移 
			}
			if(j>=cntb[i][2]&&f[i-1][j-cntb[i][2]]){
				f[i][j]=1;
				chos[i][j]=2;
				from[i][j]=j-cntb[i][2];
			}
		}
	}
	for(int i=n/2;i>=1;--i){//从一半（差为0或1）开始尝试答案
		if(f[blo][i]){
			ans=i;
			break;
		}
	}
	printf("%d ",ans);
	int i=blo,j=ans;//从ans的情况向前找出答案
	while(i&&j){
		int color=chos[i][j];//f[i][j]是哪种颜色
		for(int k=0;k<v[i][color].size();k++){
			t[v[i][color][k]]=1;//用桶标记这个人是否为当前组的人
		}
		j=from[i--][j];//f[i][j]从哪转移来的
	}
	for(int i=1;i<=n;++i) if(t[i]) printf("%d ",i);puts("");
	printf("%d ",n-ans);
	for(int i=1;i<=n;++i) if(!t[i]) printf("%d ",i);
	return 0;
}
```
