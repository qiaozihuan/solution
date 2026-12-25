## 分析
对于这一类有关棋盘的问题，首先我们就可以想到二分图，然后看一看数据范围，$1 \le n,m \le 100$，很明显就是匈牙利算法。

首先，按奇偶性染色将棋盘转化为二分图，如果这是完全匹配的图，那么放棋子的人必输，因为无论怎么放，都会放到一个匹配点，另一个人都可以通过匹配边到另一个点，由于无法回头，走过的边不能再走，放棋子的人只能走一条非匹配边又到一个匹配点，由于是完全匹配的图，所以另一个人肯定又能走一条匹配边，如此循环，直到放棋子的人走不下去为止。

而如果这是非完全匹配的图，则恰恰相反，放棋子的人必赢，他只用把棋子放到图中最大匹配上非必需的点，则另一个人只能走到一个最大匹配上的必需点，因为如果这是一个非必需点，那么肯定又可以增广，然后放棋子的人就可以沿着最大匹配边走到另一个点，又是一个循环，直到另一个人走不了为止。

所以我们只用先判断是不是完全匹配图，再找到所有非必需的点输出即可。

注：最大匹配的非必需点是指删掉它后最大匹配数不变的点。

## 做法

先求最大匹配再从没选入最大匹配的点 dfs，如果找到一个与从没选入最大匹配的点同一侧的点，那么它也是非必需的点因为它一定可以被没选入最大匹配的那个点替代。

## code
```cpp
#include<bits/stdc++.h>

using namespace std;

int n,m,tim=1;
char a[105][105];
int f[105][105];
int clor[10005];
int k[10005];
bool mark[10005],book[10005];
struct jie{
	int net,to;
}e[40005];
int hed[10005],W=1;
void _add(int a1,int b1){
	e[W]=(jie){hed[a1],b1},hed[a1]=W++;
	return;
}
bool _dfs(int x){
	for(int j=hed[x];j;j=e[j].net){
		int y=e[j].to;
		if(mark[y])continue;
		mark[y]=1;
		if(k[y]==0||_dfs(k[y])){
			k[y]=x;
			return true;
		}
	}
	return false;
}
void _fid(int x){
	if(book[x])return;
	book[x]=1;
	for(int j=hed[x];j;j=e[j].net){
		int y=e[j].to;
		_fid(k[y]);
	}
	return;
}

int main(){
	scanf("%d%d",&n,&m);
	for(int i=1;i<=n;i++){
		scanf("%s",a[i]+1);
	}
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			if(a[i][j]=='#')continue;
			f[i][j]=tim++;
			if(a[i-1][j]=='.')_add(f[i][j],f[i-1][j]),_add(f[i-1][j],f[i][j]);
			if(a[i][j-1]=='.')_add(f[i][j],f[i][j-1]),_add(f[i][j-1],f[i][j]);
		}
	}
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			clor[f[i][j]]=(i+j)%2;
		}
	}
	int ans=0;
	for(int i=1;i<=tim-1;i++){
		if(clor[i]){
			memset(mark,0,sizeof(mark));
			ans+=_dfs(i);
		}
	}
	if(ans*2==tim-1){
		printf("LOSE\n");
		return 0;
	}
	printf("WIN\n");
	for(int i=1;i<=tim-1;i++){
		if(k[i])k[k[i]]=i;
	}
	for(int i=1;i<=tim-1;i++){
		if(k[i]==0)_fid(i);
	}
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			if(book[f[i][j]]){
				printf("%d %d\n",i,j);
			}
		}
	}
	return 0;
}
``````
