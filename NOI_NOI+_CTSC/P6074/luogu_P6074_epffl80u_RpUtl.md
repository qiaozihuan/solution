很明显是分数规划。

二分 $mid$，然后判断是否存在一条路径满足 $\frac{\sum a_i}{\sum b_i}\le mid$，整理一下可以转化为是否存在一条路径，满足 $\sum (a_i-mid\times b_i)\le 0$。

我们给每个点附上权值 $v_i=(a_i-mid\times b_i)$，问题就是求出一条路径，在满足路径上的边数为 $m$ 的同时最小化路径上点权和，然后直接判断这个和是否小于等于 $0$ 即可。

这里使用点分治即可，我们在计算时维护一个额外的辅助数组，计算完后再重置即可，总时间复杂度为 $O(n\log n\log V)$。

这样是无法通过的，我们可以加上一个小剪枝：如果当前分治的子树大小小于 $m$，则直接返回。加上快读后就可以通过本题了。


```cpp
#include <iostream>
#include <cstdio>
#include <vector>
#include <cstring>
#define mp make_pair
using namespace std;
const int N=2e5+10;
const double inf=1e15;
const int MAXSIZE=(1<<20);
char buf[1<<20],*p1,*p2;
#define gc() (p1==p2&&(p2=(p1=buf)+fread(buf,1,MAXSIZE,stdin),p1==p2)?EOF:*p1++)
inline void read(int &a){
	int x=0,f=1;char ch=gc();
	while(!isdigit(ch)){if(ch=='-')f=-1;ch=gc();}
	while(isdigit(ch))x=(x<<3)+(x<<1)+ch-48,ch=gc();
	return a=x*f,void();
}
int n,m,a[N],b[N],siz[N],mx[N],rt,vis[N],tot;
int idx,ver[N],to[N<<1],nxt[N<<1];
double L,R,M,val[N],ans,dis[N];
struct node{
    int len,from;
    double val;
    void init(int a,int b,double c){len=a,from=b,val=c;}
}q[N];
void add(int x,int y){
    to[++idx]=y,nxt[idx]=ver[x],ver[x]=idx;
}
void dfs_root(int x,int fa,int sum){
    siz[x]=1,mx[x]=0;
    for(int i=ver[x];i;i=nxt[i]){
        int y=to[i];if(y==fa||vis[y])continue;
        dfs_root(y,x,sum),siz[x]+=siz[y];
        mx[x]=max(mx[x],siz[y]);
    }
    mx[x]=max(mx[x],sum-siz[x]);
    if(mx[rt]>mx[x])rt=x;return;
}
void dfs_dis(int x,int fa,int sum,double res,int tp){
    q[++tot].init(sum,tp,res);
    for(int i=ver[x];i;i=nxt[i]){
        int y=to[i];if(y==fa||vis[y])continue;
        dfs_dis(y,x,sum+1,res+val[y],tp);
    }
    return;
}
void calc(int u){
    q[tot=1].init(0,-1,0);
    for(int i=ver[u];i;i=nxt[i]){
        int v=to[i];if(vis[v])continue;
        dfs_dis(v,u,1,val[v],v);
    }
    for(int i=1,j=1;i<=tot;i++){
        while(q[j].from!=q[i].from)dis[q[j].len]=min(dis[q[j].len],q[j].val+val[u]),j++;
        if(q[i].len<=m)ans=min(ans,q[i].val+dis[m-q[i].len]);
    }
    for(int i=1;i<=tot;i++)dis[q[i].len]=inf;
    return;
}
void solve(int u){
    vis[u]=1,calc(u);
    for(int i=ver[u];i;i=nxt[i]){
        int v=to[i];if(vis[v])continue;
        if(siz[v]<m)continue;
        rt=0,dfs_root(v,u,siz[v]);solve(rt);
    }
    return;
}
bool check(double mid){
    memset(vis,0,sizeof(vis));
    for(int i=0;i<=n;i++)dis[i]=inf;
    for(int i=1;i<=n;i++)val[i]=(double)(a[i]-mid*b[i]);
    ans=inf,rt=0,dfs_root(1,1,n),solve(rt);
    if(ans<=0)return 1;
    else return 0;
}
int main(){
    read(n),read(m);
    for(int i=1;i<=n;i++)read(a[i]),R=max(R,a[i]*1.0);
    for(int i=1;i<=n;i++)read(b[i]);
    for(int i=1,u,v;i<n;i++){
        read(u),read(v);
        add(u,v),add(v,u);
    }
    mx[0]=0x3f3f3f3f;
    memset(dis,0x3f,sizeof(dis));
    for(int T=1;T<=23;T++){
        M=(L+R)/2;
        if(check(M))R=M;
        else L=M;
    }
    if(!check(R))printf("-1\n");
    else printf("%.2lf",R);
    return 0;
}
```

复建淀粉质。

如有错误，请指出。
