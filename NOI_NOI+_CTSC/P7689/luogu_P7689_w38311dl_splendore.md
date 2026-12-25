### 题意
用 $2×3$ 或 $3×2$ 的方块尽量填满 $N×M$ 的格子（有地方不可填）。

### 思路
考虑到二进制不能很好的表示状态，所以我们将状态压位成三进制。

可表示为如下：
```
2 2
1 1
0 0
```
```
1 1 1
0 0 0
```
那么我们就可以上记忆化搜索了。
代码如下：
```
#include<cstdio>
#include<cstring>
#include<algorithm>
using namespace std;
constexpr int d[]={1,3,9,27,81,243,729,2187,6561,19683,59049};
int n,m,k,f[2][59049];
bool g[151][11];
inline int get(int x,int p){return x%d[p]/d[p-1];}
inline bool vaild(int r,int c,int x){return !g[r][c]&&!get(x,m-c+1);}
void dfs(int r,int num,int now,int p,int s){
	if(!p)return f[r&1][now]=max(f[r&1][now],f[(r-1)&1][num]+s),void();
	int pre=get(num,p);
	if(!pre){
		dfs(r,num,now*3,p-1,s);
		if(p>=2&&vaild(r,m-p+1,num)&&vaild(r,m-p+2,num)){
			dfs(r,num,(now*3+2)*3+2,p-2,s+1);
			if(p>=3&&vaild(r,m-p+3,num))
				dfs(r,num,((now*3+1)*3+1)*3+1,p-3,s+1);
		}
	}
	else if(!g[r][m-p+1])dfs(r,num,now*3+(pre==2),p-1,s);
}
int main(){
	int T;scanf("%d",&T);
	while(T--){
		scanf("%d%d%d",&n,&m,&k);
		memset(g,0,sizeof(g));
		for(int i=1,x,y;i<=k;++i)
			scanf("%d%d",&x,&y),g[x][y]=1;
		memset(f,0xbf,sizeof(f));f[0][0]=0;
		for(int i=1;i<=n;++i)
			for(int j=0;j<d[m];++j)
				if(f[(i-1)&1][j]>=0)
					dfs(i,j,0,m,0),f[(i-1)&1][j]=0xbfbfbfbf;
		printf("%d\n",f[n&1][0]);
	}
	return 0;
}
```
