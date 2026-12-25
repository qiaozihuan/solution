前置知识：[匈牙利算法](https://blog.csdn.net/qq_52302919/article/details/132170356)

![](https://cdn.luogu.com.cn/upload/image_hosting/0f7a6v3f.png)

如上图，是一个国际象棋的棋盘，我们可以发现一匹马能跳到的格子的颜色一定和它所在格子的颜色是相反的。

例如：一匹马在白色格子 $(1,1)$ 上，它可以跳到 $(2,3)$ 和 $(3,2)$ 上，这两个格子都是黑色，与 $(1,1)$ 的颜色相反。

于是我们可以将每个位置与能跳到的位置连边（不让到达的格子不连），这样就构成了一个二分图（所有白色格子是一部分，所有黑色格子是一部分）。

我们还可以发现，如果想让所有的马都不能互相吃，那么这个二分图里一条边的两个点最多只能选一个点放马，所以这题就是让我们在一个二分图里相邻的两个点只能选一个，问最多能选多少个点。

那么这个问题就被我们转化成了求一个[二分图的最大独立集](https://www.cnblogs.com/ZeonfaiHo/p/6764486.html)的问题。

**根据定理**： $二分图的最大独立集 = 二分图顶点数 − 二分图最大匹配数$

所以我们只要用格子数减去二分图的最大匹配数再减去不能选的格子个数就能求出答案。

```cpp
#include<cstdio>
#include<cstring>
using namespace std;
const int N=1e5+10,M=110;
int h[N],e[N],ne[N],idx;
int match[N],n,m,t,ans;
bool st[N];
bool f[M][M];
int dx[8]={-1,-2,-2,-1,1,2,2,1};
int dy[8]={-2,-1,1,2,-2,-1,1,2};
inline int id(int x,int y){
	return (x-1)*m+y;
}//表示格子(x,y)的编号
void add(int a,int b){
	e[idx]=b,ne[idx]=h[a],h[a]=idx++;
}
bool found(int x){
	for(int i=h[x];~i;i=ne[i]){
		int j=e[i];
		if(!st[j]){
			st[j]=true;
			if(!match[j]||found(match[j])){
				match[j]=x;
				return true;
			}
		}
	}
	return false;
}
int main(){
	memset(h,-1,sizeof h);
	scanf("%d%d%d",&n,&m,&t);
	for(int i=1;i<=t;i++){
		int x,y;
		scanf("%d%d",&x,&y);
		f[x][y]=true;
	}
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			if(f[i][j]||((i&1)!=(j&1))) continue;//格子不是白色的或者不能选就跳出循环
			for(int k=0;k<8;k++){
				int tx=i+dx[k],ty=j+dy[k];
				if(tx<1||tx>n||ty<1||ty>m||f[tx][ty]) continue;
				add(id(i,j),id(tx,ty));
			}
		}
	}
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
		    if(f[i][j]||((i&1)!=(j&1))) continue;
			int ret=id(i,j);
			memset(st,false,sizeof st);
			if(found(ret)) ans++;
		}
	}
	printf("%d",n*m-t-ans);//总格子数-不能选的格子数-二分图的最大匹配数
	return 0;
}
