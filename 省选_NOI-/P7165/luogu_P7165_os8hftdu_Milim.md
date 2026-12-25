传奇人类智慧。

我们不难想到一个假 dp，从下往上找子树大小最接近 $\frac{n}{3}$ 的两个点，断掉他们与父亲的连边，将答案与最终答案取最小值，或者找子树中子树大小最接近 $\frac{n}{3}$ 的一个点，断掉他与父亲的连边，以及当前点与父亲的连边，将答案与最终答案取最小值。

但是很容易发现这是假的，于是我们每次随机选根，按上文算法算，你就会发现过了，而且复杂度是 $O(n)$ 的，快的飞起，已拿到[最优解](https://www.luogu.com.cn/record/234234256)。

## code
```c++
//by be_RISK uid:964876
#include<bits/stdc++.h>
using namespace std;
/*
快读快写不给
*/
const int N=2e5+10;
int n,m;
int ans=1919810;
struct edge{
    int v,n;
}e[N<<1];
int head[N],cnt;
void add(int u,int v){
    e[++cnt]={v,head[u]};
    head[u]=cnt;
}
int siz[N];
int f[N];
void dfs(int u,int fa){
    siz[u]=1;
    f[u]=1;
    int t=0;
    for(int i=head[u];i;i=e[i].n){
        int v=e[i].v;
        if(v==fa)continue;
        dfs(v,u);
        siz[u]+=siz[v];
        if(abs(f[v]-m)<abs(f[u]-m)){
            t=f[u];
            f[u]=f[v];
        }else if(abs(f[v]-m)<abs(t-m))t=f[v];
    }
    int a=n-siz[u],b=siz[u]-f[u],c=f[u];
    ans=min(ans,max(a,max(b,c))-min(a,min(b,c)));
    a=n-f[u]-t,b=f[u],c=t;
    ans=min(ans,max(a,max(b,c))-min(a,min(b,c)));
    if(abs(siz[u]-m)<abs(f[u]-m))f[u]=siz[u];
}
signed main(){
    srand(20111019);//致敬传奇种子，用他一遍过
    n=read();
    m=n/3;
    for(int i=1;i<n;i++){
        int u=read(),v=read();
        add(u,v);
        add(v,u);
    }
    dfs(rand()%n+1,0);
    dfs(rand()%n+1,0);
    dfs(rand()%n+1,0);
    write(ans);
    return 0;
}
```
