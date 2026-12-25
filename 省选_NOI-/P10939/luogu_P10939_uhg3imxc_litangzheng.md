### 思路
![](https://cdn.luogu.com.cn/upload/image_hosting/9hy4knix.png)  
如图，这是一只象棋里的马，打钩的格子代表它能跳到这里来。  

观察一下，发现对于一只马，它只能从黑色格子跳到白色格子，从白色格子跳到黑色格子，而不能从白色格子跳到白色格子或从黑色格子跳到黑色格子。  

这个性质让我们想到了二分图，也就是一张图 $G$ 分为两个点集 $U$ 与 $V$ ，每个点集里没有互相相连的边，我们也就可以看成左边点集是白色格子，右边点集是黑色格子，如果两点连线表示马可以从这个格子跳到那个格子。  

两只马不能互相攻击，又让我们想到了最大独立集问题，也就是在一张图中选出最大的子集 $G$ ，使 $G$ 中任何一点都不连通，放在此题中就是最多的马都不能互相攻击。  

由于二分图的最大独立集等于总点数减最大匹配数，再将最大独立集减去 $T$ 就是答案了。  

### 代码  


```cpp
#include<bits/stdc++.h>
#define N 1005
using namespace std;
bool mp[N][N],st[N*N];
int n,m,t,head[N*N],cnt=1,dx[] = {0, -2, -2, -1, -1, 1, 1, 2, 2}, dy[] = {0, -1, 1, -2, 2, -2, 2, -1, 1},ans,match[N*N];
struct Edge{
    int to,nxt;
}edge[N*N];
void addedge(int u,int v){
    edge[cnt].to=v;
    edge[cnt].nxt=head[u];
    head[u]=cnt++;
}
bool find(int x){
	for(int i=head[x];i;i=edge[i].nxt){
		int to=edge[i].to;
		if(!st[to]){
			st[to]=1;
			if(match[to]==0||find(match[to])){
				match[to]=x;
				return 1;
			}
		}
	}
	return 0;
}//最大匹配模板
int main(){
    cin>>n>>m>>t;
    for(int i=1;i<=t;i++){
        int x,y;
        cin>>x>>y;
        mp[x][y]=1;
    }
    for(int i=1;i<=n;i++){
        for(int j=1;j<=m;j++){
            for(int k=1;k<=8;k++){
                int x=i+dx[k],y=j+dy[k];
                if(x>=1&&x<=n&&y>=1&&y<=m&&!mp[i][j] &&(x+y) & 1&&!mp[x][y])
                    addedge((i-1)*m+j,(x-1)*m+y);
            }
        }
    }//核心是这一段建图
    for(int i=1;i<=n*m;i++){
		memset(st,0,sizeof(st));
		if(find(i)) ans++;
	}
	cout<<n*m-t-ans;//注意要减去T
}
```
