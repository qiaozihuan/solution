神入出题人，早就听说这个题暴力获得大把分数，来写了又发现数据范围神秘，实际数据 $x\le n$ 非要写 $x\le 10^9$，学习谐音替换？（主播已经发工单改对题面）

相当于每个节点有一个置换操作，对路径操作结果询问单点。

注意到这里的置换操作 $(a,b)$ 满足连续操作两次能抵消，于是可以把路径拆为 $x\rightarrow 1,1\rightarrow g=\operatorname{lca}(x,y),g,g\rightarrow 1,1\rightarrow y$，只需维护到根链的正反向操作结果。

维护右乘是简单的，维护左乘也只需再维护逆排列，因此直接离线 dfs 即可。

时间复杂度瓶颈在于求 lca，我认为线性不一定更快于是写了斜二倍增，$O(q\log n)$。

怎么好多人喷卡常，换成快读快写用脚过。

:::success[点击查看参考代码]
```cpp
#include<bits/stdc++.h>
#define TIME chrono::duration_cast<chrono::milliseconds>(chrono::high_resolution_clock::now().time_since_epoch()).count()
#define rep(i,l,r) for(int qwp=(r),i=(l);i<=qwp;i++)
#define per(i,r,l) for(int qwp=(l),i=(r);i>=qwp;i--)
#define pb push_back
#define clr clear
using namespace std;
namespace c0dE1ng{
constexpr int N=1e6+5;
inline int frint(){int n=0;char c=getchar();while(!isdigit(c))n=n*10+c-48,c=getchar();while(isdigit(c))n=n*10+c-48,c=getchar();return n;}
void wrint(int x){if(x>9)wrint(x/10);putchar(x%10+48);}
int n,q,a[N],b[N];vector<int>g[N];
int qx[N],qy[N],qg[N],qw[N];
int fa[N],de[N],lt[N];void dfs1(int u){
    const int t=de[u]-de[lt[u]]==de[lt[u]]-de[lt[lt[u]]]?lt[lt[u]]:u;
    for(auto v:g[u])if(v!=fa[u])fa[v]=u,de[v]=de[u]+1,lt[v]=t,dfs1(v);
}
inline int lca(int x,int y){
    if(de[x]>de[y])swap(x,y);
    while(de[x]<de[y])y=de[x]<=de[lt[y]]?lt[y]:fa[y];
    while(x!=y)(lt[x]==lt[y])?(x=fa[x],y=fa[y]):(x=lt[x],y=lt[y]);
    return x;
}
int fr[N],to[N];
inline void L(const int a,const int b){const int x=to[a],y=to[b];fr[x]=b,fr[y]=a,to[a]=y,to[b]=x;}
inline void R(const int a,const int b){const int x=fr[a],y=fr[b];to[x]=b,to[y]=a,fr[a]=y,fr[b]=x;}
vector<int>buc[N];
void dfs2(int u){L(a[u],b[u]);for(auto i:buc[u])qw[i]=to[qw[i]];for(auto v:g[u])if(v!=fa[u])dfs2(v);L(a[u],b[u]);}
void dfs3(int u){R(a[u],b[u]);for(auto i:buc[u])qw[i]=to[qw[i]];for(auto v:g[u])if(v!=fa[u])dfs3(v);R(a[u],b[u]);}
void main(){
    n=frint(),q=frint();rep(i,1,n)a[i]=frint();rep(i,1,n)b[i]=frint();
    rep(_,1,n-1){int x,y;x=frint(),y=frint();g[x].pb(y),g[y].pb(x);}de[1]=1,dfs1(1);
    rep(i,1,q)qx[i]=frint(),qy[i]=frint(),qw[i]=frint(),qg[i]=lca(qx[i],qy[i]);
    rep(i,1,n)fr[i]=to[i]=i;rep(i,1,q)buc[qx[i]].pb(i);dfs2(1);
    rep(i,1,n)buc[i].clr();rep(i,1,q)buc[qg[i]].pb(i);dfs3(1);
    rep(i,1,q)if(qw[i]==a[qg[i]])qw[i]=b[qg[i]];else if(qw[i]==b[qg[i]])qw[i]=a[qg[i]];
    dfs2(1);rep(i,1,n)buc[i].clr();rep(i,1,q)buc[qy[i]].pb(i);dfs3(1);
    rep(i,1,q)wrint(qw[i]),putchar('\n');
}
}
int main(){
    auto _Tbe=TIME;
    c0dE1ng::main();
    auto _Ted=TIME;
    cerr<<"\nTIME:"<<_Ted-_Tbe<<'\n';
    return 0;
}
/*
ulimit -s 1048576
g++ -O2 -std=c++14 -static A.cpp -o %;size %;./% < A.in > A.out
*/
```
:::
