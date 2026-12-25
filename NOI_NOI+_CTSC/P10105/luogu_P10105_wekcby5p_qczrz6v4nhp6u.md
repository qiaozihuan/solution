### 题意

给定一颗有 $n$ 个节点的无边权的树，有 $q$ 次询问，每次给定 $(x,y,z)$，找到三个点 $(u,v,w)$，满足：

$$\begin{cases}\text{dis}(u,v)=x\\\text{dis}(u,w)=y\\\text{dis}(v,w)=z\end{cases}$$

其中 $\text{dis}(u,v)$ 表示树上 $u$ 和 $v$ 两点间唯一简单路径所包含的边数。保证有解。

### Solution

注意：以下定义一颗子树的深度为其在原树中深度最大的节点的深度。

一个结论：$u\to v,u\to w,v\to w$ 的路径必然交于一点。

我们把三条路径的交点记作 $p$，则：

$$\begin{cases}\text{dis}(u,p)+\text{dis}(p,v)=x\\\text{dis}(u,p)+\text{dis}(p,w)=y\\\text{dis}(v,p)+\text{dis}(p,w)=z\end{cases}$$

于是解得：

$$\begin{cases}\text{dis}(u,p)=\frac12(x+y-z)\\\text{dis}(v,p)=\frac12(x-y+z)\\\text{dis}(w,p)=\frac12(-x+y+z)\end{cases}$$

发现 $u,v,w$ 到 $p$ 的距离一定，于是我们可以找出一个 $p$，使得 **以 $p$ 作为根** 时，在三个不相同的子树内存在合法的 $u,v,w$。

分配 $u,v,w$ 的事可以贪心搞：找出以 $p$ 作为根时，$p$ 的最大、次大、次次大深度的子树，按距离降序分配即可。

求出以 $p$ 作为根时，$p$ 的最大、次大、次次大深度的子树可以换根 DP 预处理。

现在就剩一个问题：如何找出符合条件的 $p$？

考虑我们先前的贪心。我们要找的是以 $p$ 作为根时，$p$ 的最大、次大、次次大深度的子树分别大于等于 $\text{dis}(u,p),\text{dis}(v,p),\text{dis}(w,p)$ 的最大、次大、次次大值的 $p$。

发现这是一个三维偏序，直接把询问离线跑 CDQ 分治即可。

时间复杂度 $O(n\log ^2 n)$。构造答案时倍增即可。

---

到这里已经可以通过了，但我们有更简洁的做法：三维偏序可以降成二维。

注意到我们维护的是 **存在** 一个点，满足询问的偏序关系。

而 CDQ 维护了所有满足偏序关系的点对，未免太过浪费。

考虑贪心：在前两维满足条件的情况下，第三维要尽可能大。

于是这就化为了二维。排序 + 树状数组取个 $\max$ 即可。

时间复杂度 $O(n\log n)$。

### Code

```cpp
#include<bits/stdc++.h>
using namespace std;
using ll=long long;
#define Tp template<typename T>
#define Ts template<typename T,typename... _T>
char buf[1<<20],*p1=buf,*p2=buf;
#define getchar() (p1==p2&&(p2=buf+fread(p1=buf,1,1<<20,stdin),p1==p2)?EOF:*p1++)
Tp inline void read(T& x){
    x=0;char c=getchar();bool f=0;
    for(;!isdigit(c);c=getchar())if(c=='-')f=1;
    for(;isdigit(c);c=getchar())x=x*10+(c^48);
    f&&(x=-x);
}
Ts inline void read(T& x,_T&... y){read(x),read(y...);}
Tp inline void copy(T* a,T* b,int len){for(int i=0;i<len;i++)b[i]=a[i];}
Tp inline void assign(T* a,int len,T b=0){for(int i=0;i<len;i++)a[i]=b;}
Tp inline void ckmin(T& x,T y){x=min(x,y);}
Tp inline void ckmax(T& x,T y){x=max(x,y);}
const int N=2e5+5,INF=1e9;
int n,q;
vector<int>Gr[N];
void ins(int x,int y){Gr[x].push_back(y);}
struct node1{
    int dis,x;
    bool operator <(const node1& _)const{return dis!=_.dis?dis<_.dis:x<_.x;}
    bool operator !=(const node1& _)const{return dis!=_.dis;}
};
struct node2{
    int x,y,z,op,id;
    bool operator <(const node2& _)const{
        if(x!=_.x)return x>_.x;
        if(y!=_.y)return y>_.y;
        if(z!=_.z)return z>_.z;
        return op<_.op;
    }
};
struct node3{
    int x,id;
    bool operator <(const node3& _)const{return x!=_.x?x<_.x:id<_.id;}
};
int fat[N][20],dep[N];
node1 f[N],g[N];
bool cmp(const int& a,const int& b){return !(f[a]<f[b]);}
void dfs1(int x,int fa){
    fat[x][0]=fa;
    dep[x]=dep[fa]+1;
    for(int i=0;fat[x][i];i++)
        fat[x][i+1]=fat[fat[x][i]][i];
    f[x]={0,x};
    for(auto y:Gr[x])
        if(y!=fa){
            dfs1(y,x);
            if(f[x].dis<f[y].dis+1){
                f[x]=f[y];
                f[x].dis++;
            }
        }
}
node1 pre[N],suf[N];
int out[N],len;
void dfs2(int x,int fa){
    len=0;
    for(auto y:Gr[x])
        if(y!=fa)out[++len]=y;
    pre[0]=suf[len+1]={0,0};
    for(int i=1;i<=len;i++)pre[i]=max(pre[i-1],f[out[i]]);
    for(int i=len;i>=1;i--)suf[i]=max(suf[i+1],f[out[i]]);
    for(int i=1;i<=len;i++)g[out[i]]=max(max(pre[i-1],suf[i+1]),g[x]),g[out[i]].dis++;
    for(auto y:Gr[x])
        if(y!=fa)dfs2(y,x);
}
int LCA(int x,int y){
    if(x==y)return x;
    if(dep[x]<dep[y])swap(x,y);
    for(int i=19;i>=0;i--)
        if(dep[fat[x][i]]>=dep[y])x=fat[x][i];
    if(x==y)return x;
    for(int i=19;i>=0;i--)
        if(fat[x][i]!=fat[y][i])x=fat[x][i],y=fat[y][i];
    return fat[x][0];
}
node3 c[N];
void add(int x,node3 k){
    for(;x<=n+1;x+=x&-x)
        ckmax(c[x],k);
}
node3 ask(int x){
    node3 ans={0,0};
    for(;x;x-=x&-x)
        ckmax(ans,c[x]);
    return ans;
}
node1 Q[N][3];
node2 a[N*2];int tot;
int ans[N];
int find(int p,int dis,int k){
    if(k>=Gr[p].size())return p;
    if(Gr[p][k]==fat[p][0]){
        int x=g[p].x,lca=LCA(p,x);
        if(dep[p]-dep[lca]<dis){
            dis=dep[p]+dep[x]-dep[lca]*2-dis;
            p=x;
        }
    }
    else{
        int x=f[Gr[p][k]].x;
        dis=dep[x]-dep[p]-dis;
        p=x;
    }
    for(int i=19;i>=0;i--)
        if(dis>>i&1)
            p=fat[p][i];
    return p;
}
int main(){
    read(n);
    for(int i=1;i<n;i++){
        int x,y;
        read(x,y);
        ins(x,y),ins(y,x);
    }
    dfs1(1,0);
    dfs2(1,0);
    for(int i=1;i<=n;i++){
        node1 temp=f[fat[i][0]];
        f[fat[i][0]]=g[i];
        sort(Gr[i].begin(),Gr[i].end(),cmp);
        a[++tot].id=i;
        a[tot].op=0;
        if(Gr[i].size()>=1)a[tot].x=f[Gr[i][0]].dis+1;
        if(Gr[i].size()>=2)a[tot].y=f[Gr[i][1]].dis+1;
        if(Gr[i].size()>=3)a[tot].z=f[Gr[i][2]].dis+1;
        f[fat[i][0]]=temp;
    }
    read(q);
    for(int i=1;i<=q;i++){
        int x,y,z,s;
        read(x,y,z);
        s=(x+y+z)>>1;
        Q[i][0]={s-z,0};
        Q[i][1]={s-y,1};
        Q[i][2]={s-x,2};
        sort(Q[i],Q[i]+3,[](const node1& a,const node1& b){return a.dis>b.dis;});
        a[++tot]={Q[i][0].dis,Q[i][1].dis,Q[i][2].dis,1,i};
    }
    sort(a+1,a+tot+1);
    for(int i=1;i<=tot;i++){
        if(a[i].op)ans[a[i].id]=ask(n-a[i].y+1).id;
        else add(n-a[i].y+1,{a[i].z,a[i].id});
    }
    for(int i=1;i<=q;i++){
        int p=ans[i];
        Q[i][0].dis=find(p,Q[i][0].dis,0);
        Q[i][1].dis=find(p,Q[i][1].dis,1);
        Q[i][2].dis=find(p,Q[i][2].dis,2);
        sort(Q[i],Q[i]+3,[](const node1& a,const node1& b){return a.x<b.x;});
        printf("%d %d %d\n",Q[i][0].dis,Q[i][1].dis,Q[i][2].dis);
    }
    return 0;
}
```
