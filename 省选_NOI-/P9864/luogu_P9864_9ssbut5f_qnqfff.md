### 思路

题目相当于将树划分成若干连通块，且每个块中有一个特殊点，以这个特殊点为根，这个连通块的贡献为边数减去深度的最大值，前者的和为 $2(n-k)$，因此只要最大化后者，题目变成选若干条不交链满足有且仅有一个端点为特殊点，直接设 $f_{u,0/1/2/3}$ 表示考虑到 $u$ 子树内，这个点没有链，这个点有一条无特殊点作为端点且能向上延伸的链，这个点有一条有特殊点作为端点且能向上延伸的链，这个点有一条有特殊点作为端点且不能向上延伸的链，转移分讨即可。

### 代码

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++)
char buf[1<<23],*p1=buf,*p2=buf;
int read(){int p=0,flg=1;char c=getchar();while(c<'0'||c>'9'){if(c=='-') flg=-1;c=getchar();}while(c>='0'&&c<='9'){p=p*10+c-'0';c=getchar();}return p*flg;}
int n,k,a[500010],f[500010][4],g[4];vector<int>e[500010];
signed main(){
    n=read();k=read();for(int i=1;i<=k;i++) a[read()]=1;for(int i=1;i<n;i++){int u=read(),v=read();e[u].push_back(v);e[v].push_back(u);}
    memset(f,-0x3f,sizeof(f));memset(g,-0x3f,sizeof(g));
    function<void(int,int)>dfs=[&](int u,int fa){
        f[u][0]=f[u][a[u]+1]=0;
        for(auto v:e[u]) if(v^fa){
            dfs(v,u);for(int i:{0,1,2,3}) for(int j:{0,2,3}) g[i]=max(g[i],f[u][i]+f[v][j]);
            if(a[u]){g[2]=max(g[2],f[u][0]+f[v][1]+1);if(!a[v]) g[2]=max(g[2],f[u][0]+f[v][0]+1);}
            else{
                g[1]=max(g[1],f[u][0]+f[v][1]+1);g[2]=max(g[2],f[u][0]+f[v][2]+1);g[3]=max({g[3],f[u][1]+f[v][2]+1,f[u][2]+f[v][1]+1});
                if(a[v]) g[2]=max(g[2],f[u][0]+f[v][0]+1),g[3]=max(g[3],f[u][1]+f[v][0]+1);else g[1]=max(g[1],f[u][0]+f[v][0]+1);
            }for(int i:{0,1,2,3}) f[u][i]=g[i],g[i]=-1e9;
        }if(a[u]) f[u][3]=max(f[u][3],f[u][2]),f[u][2]=-1e9;
    };dfs(1,0);cout<<(n-k<<1)-max({f[1][0],f[1][2],f[1][3]});
    return 0;
}
```
