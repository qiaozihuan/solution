# P14402 \[JOISC 2016] 危险的滑冰 / Dangerous Skating

## 题意：

你有一个 $N \times M$ 的图，包含 `.` 和 `#`，`#` 是边界。初始时，你在 $(r_1,c_1)$，目标走到 $(r_2,c_2)$。

行走规则是这样的：上下左右随便走，每次**只能**走到 `#` 前停下来，中途**不能**停下。同时在你从这个格子走出之后，这里会变成 `#`。

问你最终能否从起点位置走到终点位置。

## 解法：

观察到这个你每次离开之后都会产生 `#`，不太好写搜索或者 DP，考虑使用最短路。

停下来只能靠路上的 `#`，走到**相邻**的点就要用到这一性质，如下图：

![](https://cdn.luogu.com.cn/upload/image_hosting/nwxw8sbb.png)

如果终点不与边界相邻，就是走两步，否则走一步。

建边的时候就像我说的这样建就好了。

### 最优证明：

要到达周围没有 `#` 的位置你就要反复利用原有和新产生的 `#`，所以要一步一步动。如果要利用已产生的 `#` 就至少要反弹 $3$ 次，所以没有更优解。

### 注意的点：

为了方便建边其实可以把二维转化成一维，链式前向星数组要开到 `8e6`，还有 `long long`。

### code:

```cpp
#include<bits/stdc++.h>
#define w(x,y) ((x-1)*m+y)
#define pii pair<int,int>
#define int long long
#define M 4001005
#define N 1005
using namespace std;
const int dx[4]={1,0,-1,0},dy[4]={0,1,0,-1};
bool vis[M];
char s[N][N];
int n,m,sx,sy,tx,ty,tot,d[M],h[M];
priority_queue<pii,vector<pii>,greater<pii>> q;
struct NN{int to,nxt,w;}e[M<<1];
void add(int x,int y,int w){e[++tot]={y,h[x],w},h[x]=tot;}
signed main(){
    scanf("%lld%lld",&n,&m);
    for(int i=1;i<=n;i++) scanf("%s",s[i]+1);
    scanf("%lld%lld%lld%lld",&sx,&sy,&tx,&ty);
    memset(d,0x3f,sizeof d),d[w(sx,sy)]=0,q.push({0,w(sx,sy)});
    for(int i=1;i<=n;i++) for(int j=1;j<=m;j++){
        if(s[i][j]=='#'){
            for(int x=i-1;x>=1&&s[x][j]!='#';x--)
                add(w(x,j),w(i-1,j),1);
            for(int x=i+1;x<=n&&s[x][j]!='#';x++)
                add(w(x,j),w(i+1,j),1);
            for(int y=j-1;y>=1&&s[i][y]!='#';y--)
                add(w(i,y),w(i,j-1),1);
            for(int y=j+1;y<=m&&s[i][y]!='#';y++)
                add(w(i,y),w(i,j+1),1);
        }
        else for(int k=0,x,y;k<4;k++)
            if(s[(x=i+dx[k])][(y=j+dy[k])]!='#'&&x>=1&&x<=n&&y>=1&&y<=m)
                add(w(i,j),w(x,y),2);
    }
	while(!q.empty()){
		int x=q.top().first,y=q.top().second;q.pop();
		if(!vis[y]){
            vis[y]=1;
            for(int i=h[y],j;i;i=e[i].nxt)
                if(d[(j=e[i].to)]>x+e[i].w)
                    d[j]=x+e[i].w,q.push({d[j],j});
        }
	}
    if(d[w(tx,ty)]>1e18) d[w(tx,ty)]=-1;
    printf("%lld",d[w(tx,ty)]);
    return 0;
}
```

注：第一次写题解，被打回来三次了，望通过！
