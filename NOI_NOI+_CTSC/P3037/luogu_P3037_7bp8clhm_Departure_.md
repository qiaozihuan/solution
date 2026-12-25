提供一个不用分讨的做法。

## [[USACO11DEC] Simplifying the Farm G](https://www.luogu.com.cn/problem/P3037)

> $n$ 个点 $m$ 条边的无向图，至多存在 $3$ 条长度相等的边，求最小生成树的大小和个数。
>
> $n\le 4\cdot 10^4$，$m\le 10^5$。

先求出最小生成树。一条非树边 $(u,v,w)$ 能造成贡献当且仅当用其替换某条树边后还是树且边权和不变，显然可供替换的树边一定在 $u$ 到 $v$ 的路径上。**一个边权至多出现 $3$ 次，所以不会同时存在 $2$ 对能互相替换的树边和非树边**。于是，若路径上长度为 $w$ 的边有 $x\in\{0,1,2\}$ 条，这条非树边就能多造成 $x$ 的方案数。

那么开一个下标为边权的桶 $b$，对于每条树边 $(u,v,w)$，令 $b_w=1$；对于每条非树边 $(u,v,w)$，若 $u$ 到 $v$ 路径上有 $x$ 条长度为 $w$ 的边，令 $b_w\gets b_w+x$。最后扫一遍整个桶，将所有非 $0$ 位相乘即为答案。

问题转化为求路径上某一个边权的出现次数，可以用主席树实现，时间复杂度 $O(n\log n)$。

~~等下，不会有人真的敲了一遍主席树吧（~~

4e4，你想到了什么？bitset！一个边权至多出现 $3$ 次，我们可以像插头 dp 那样，用二进制维护四进制，卡一下常能过。这个做法代码就不放了 /tx。时间复杂度 $O(n^2/w)$。

```cpp
#include<iostream>
#include<algorithm>
#include<queue>
#ifdef ONLINE_JUDGE
#define getchar() (p_==q_&&(q_=(p_=b_)+fread(b_,1,s_,stdin),p_==q_)?-1:*p_++)
#define putchar(x_) ((r_-o_<s_)?(*r_++=x_):(flush(),r_=o_,*r_++=x_))
bool t_=(std::cin.tie(0),std::cout.tie(0),std::ios_base::sync_with_stdio(0));
#endif
#define flush() (fwrite(o_,r_-o_,1,stdout),fflush(stdout),0)
#define exit(_) exit(flush())
using namespace std;constexpr signed s_=1<<20;char b_[s_],o_[s_],*p_=b_,*q_=b_,*r_=o_;template<class T_>bool fr(T_&x_){x_=0;char c_=0,f_=0;do{if(c_=='-')f_=1;if((c_=getchar())==-1)return 0;}while(c_<48||c_>57);do {x_=x_*10+c_-48;if((c_=getchar())==-1)break;}while(c_>47&&c_<58);if(f_)x_=-x_;return 1;}template<class T_>void fw(T_ x_){char d_[40],l_=-1;if(x_<0)x_=-x_,putchar('-');do d_[++l_]=x_%10+48;while(x_/=10);do putchar(d_[l_]);while(~--l_);}

constexpr int maxn=4e4+5;

int n,m;
struct _E{int u,v,w,tr;}E[(int)1e5+5];

struct _eg{int pre,v,w;}eg[maxn*2];int ei=1,eh[maxn];
void ea(int u,int v,int w){eg[++ei]={eh[u],v,w};eh[u]=ei;}

struct _uni{
    int fa[maxn];void init(int len){for(int i=0;i<=len;i++)fa[i]=i;}
    int find(int x){return x==fa[x]?fa[x]:fa[x]=find(fa[x]);}
    void mer(int x,int y){x=find(x),y=find(y);fa[x]=y;}
}uni;
int kru(){
    sort(E+1,E+m+1,[](const _E& a,const _E& b){return a.w<b.w;});
    uni.init(n);int cnt=0,res=0;
    for(int i=1;i<=m;i++){
        int u=E[i].u,v=E[i].v,w=E[i].w;
        if(uni.find(u)!=uni.find(v)){
            uni.mer(u,v);
            ea(u,v,w),ea(v,u,w);
            res+=w;
            E[i].tr=1;
            if(++cnt==n-1)break;
        }
    }
    return res;
}

struct _hjt{
    int tot,rt[maxn];
    struct _nd{int ch[2],cnt;}nd[maxn*32];
    #define lc(x) nd[x].ch[0]
    #define rc(x) nd[x].ch[1]
    #define mid ((l+r)>>1)
    void ins(int x,int &y,int l,int r,int val){
        nd[y=++tot]=nd[x],nd[y].cnt++;
        if(l==r)return;
        if(val<=mid)ins(lc(x),lc(y),l,mid,val);
        else ins(rc(x),rc(y),mid+1,r,val);
    }
    int qry(int x,int y,int l,int r,int val){
        if(!y)return 0;
        if(l==r)return nd[y].cnt-nd[x].cnt;
        if(val<=mid)return qry(lc(x),lc(y),l,mid,val);
        else return qry(rc(x),rc(y),mid+1,r,val);
    }
}hjt;

int fa[maxn][17],dep[maxn];
int lca(int x,int y){
    if(dep[x]<dep[y])swap(x,y);
    for(int k=__lg(dep[x]);k>=0;k--)
        if(dep[fa[x][k]]>=dep[y])
            x=fa[x][k];
    if(x==y)return x;
    for(int k=__lg(dep[x]);k>=0;k--)
        if(fa[x][k]!=fa[y][k])
            x=fa[x][k],y=fa[y][k];
    return fa[x][0];
}
void dfs(int u,int lst,int w){
    dep[u]=dep[lst]+1,fa[u][0]=lst;
    for(int k=0;fa[u][k];k++)fa[u][k+1]=fa[fa[u][k]][k];
    hjt.ins(hjt.rt[lst],hjt.rt[u],1,1e6,w);
    for(int e=eh[u];e;e=eg[e].pre){
        int v=eg[e].v;
        if(v==lst)continue;
        dfs(v,u,eg[e].w);
    }
}

signed main(){
    fr(n),fr(m);
    for(int i=1;i<=m;i++)fr(E[i].u),fr(E[i].v),fr(E[i].w);
    fw(kru()),putchar(32);
    dfs(1,0,0);
    static int buc[(int)1e6+5];
    for(int i=1;i<=m;i++)if(E[i].tr)buc[E[i].w]=1;
    for(int i=1;i<=m;i++)if(!E[i].tr){
        int u=E[i].u,v=E[i].v,w=E[i].w;
        int lca=::lca(u,v);
        buc[w]+=hjt.qry(hjt.rt[lca],hjt.rt[u],1,1e6,w);
        buc[w]+=hjt.qry(hjt.rt[lca],hjt.rt[v],1,1e6,w);
    }
    long long ans=1;
    for(int i=1;i<=1e6;i++)if(buc[i])ans=ans*buc[i]%(int)(1e9+7);
    fw(ans);
    exit(0);
}
```
