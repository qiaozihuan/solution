怎么大家都用的是整体二分？看来还是我太弱了/ll

这里提供一种扫描线+树套树的做法。常数比较大，但易于理解。

建议先完成[【模板】树状数组 2](https://www.luogu.com.cn/problem/P3368) 、[【模板】扫描线 & 矩形面积并](https://www.luogu.com.cn/problem/P5490) 、[【模板】树套树](https://www.luogu.com.cn/problem/P3380) 后再看本篇题解。

## 正篇：

通过 $dfs$ 序来判断一条路径包含另一条路径的方法，可以去查看其它题解，这里直接给出结论。

包含 $u \rightarrow v$ 的路径 $x \rightarrow y$ 要满足以下条件（此处默认 $L_u < L_v$）：

$1$.如果 $lca(u,v)\ne u$，则点 $(L_x,L_y)$ 在矩形 $\{(L_u,L_v),(R_u,R_v)\}$ 中。

$2$.如果 $lca(u,v)=u$，则点 $(L_x,L_y)$ 在矩形 $\{(1,L_v),(L_z-1,R_v)\}\cup\{(L_v,R_z+1),(R_v,n)\}$ 中,其中 $z$ 是 $u \rightarrow v$ 路径上的第一个点。

问题就转化为了求包含某个点的所有矩形中权值第 $k$ 小的值。

这时候就可以扫描线扫描纵坐标，树套树外层维护横坐标，内层维护矩形的权值。

将每个矩形按照下边界从小到大排序，扫描到下边界时将对应的权值+1，扫描到上边界时将对应的权值-1，由于要做的只是区间修改和单点查询，所以外层可以直接用树状数组做差分。

将每个询问 $(L_x,L_y)$ 按照纵坐标排序，对于每一个询问处理完矩形以后即可在内层树套树上二分得出答案。

时间复杂度：$O(n \log^3 n)$,记得树套树的数组要开大些。

$code$：

```cpp
#include<bits/stdc++.h>
#define MAXN 40005
#define M (L+R>>1)
#define low(x) (x&(-x))
#define pb push_back
using namespace std;
int n,m,q,cnt,tot1,tot2,tot3,num,d[MAXN],wc[MAXN],st[MAXN],ed[MAXN];
int sz[MAXN],dep[MAXN],rt[MAXN],fa[MAXN],top[MAXN],tmp[MAXN],ans[MAXN];
vector<int> G[MAXN];
//st[i] 即为 L[i],ed[i] 即为 R[i]
struct qur{
    int u,v,k,id;
    friend bool operator<(const qur &x,const qur &y){
        return st[x.v]<st[y.v];
    }
}Q[MAXN];
struct xian{
    int l,r,h,v,w;
    friend bool operator<(const xian &x,const xian &y){
        return x.h<y.h;
    }
}p[MAXN<<2];
//树状数组套权值线段树部分
struct tree{
    int ls,rs,v;
}t[MAXN<<8];
void pushup(int o){
    t[o].v=t[t[o].ls].v+t[t[o].rs].v;
    return;
}
void change(int &o,int L,int R,int w,int v){
    if (!o) o=++tot3;
    if (L==R) {t[o].v+=v;return;}
    if (w<=M) change(t[o].ls,L,M,w,v);
    else change(t[o].rs,M+1,R,w,v);
    pushup(o);
}
void add(int o,int w,int v){
    for (int i=o;i<=n;i+=low(i))
      change(rt[i],1,tot1,w,v);
    return;
}
int query(int L,int R,int k){
    if (L==R) return L;int sum=0;
    for (int i=1;i<=num;i++) sum+=t[t[tmp[i]].ls].v;
    if (sum>=k){
        for (int i=1;i<=num;i++) tmp[i]=t[tmp[i]].ls;
        return query(L,M,k);
    }
    else{
        for (int i=1;i<=num;i++) tmp[i]=t[tmp[i]].rs;
        return query(M+1,R,k-sum);
    }
}
int qry(int x,int k){
    num=0;
    for (int i=x;i;i-=low(i)) tmp[++num]=rt[i];
    return query(1,tot1,k);
}
//这里通过树剖来求 LCA
void dfs1(int u,int f){
    fa[u]=f,sz[u]=1,dep[u]=dep[f]+1;
    for (auto v:G[u]){
        if (v==f) continue;
        dfs1(v,u);sz[u]+=sz[v];
        if (sz[v]>sz[wc[u]]) wc[u]=v;
    }
    return;
}
void dfs2(int u,int Top){
    top[u]=Top,st[u]=++cnt;
    if (wc[u]){
        dfs2(wc[u],Top);
        for (auto v:G[u]){
            if (v==fa[u]||v==wc[u]) continue;
            dfs2(v,v);
        }
    }
    ed[u]=cnt;
    return;
}
int lca(int x,int y){
    while(top[x]^top[y]){
        if (dep[top[x]]<dep[top[y]]) swap(x,y);
        x=fa[top[x]];
    }
    return dep[x]<dep[y] ? x:y;
}
int son(int x,int y){      //求 y->x 路径上的第一个点，注意 x 深度更深
    while(top[x]^top[y]){
        if (fa[top[x]]==y) return top[x];
        x=fa[top[x]];
    }
    return wc[y];
}
int main(){
    cin>>n>>m>>q;
    for (int i=1;i<n;i++){
    	int u,v;cin>>u>>v;
        G[u].pb(v),G[v].pb(u);
    }
    dfs1(1,0),dfs2(1,0);
    for (int i=1;i<=m;i++){
    	int a,b,c;
    	cin>>a>>b>>c;d[i]=c;
        if (st[a]>st[b]) swap(a,b);
        int z=lca(a,b);
        if (z!=a){
            p[++tot2]={st[a],ed[a],st[b],1,c};
            //如果 ed[b]=n 则不必添加矩形的上边界，下面同理
            if (ed[b]<n) p[++tot2]={st[a],ed[a],ed[b]+1,-1,c};
        }
        else{
            z=son(b,a);
            p[++tot2]={1,st[z]-1,st[b],1,c};
            if (ed[b]<n) p[++tot2]={1,st[z]-1,ed[b]+1,-1,c};
            if (ed[z]<n) p[++tot2]={st[b],ed[b],ed[z]+1,1,c};
        }
    }
    sort(p+1,p+tot2+1);            //将矩形的边从低到高排序
    sort(d+1,d+m+1),tot1=unique(d+1,d+m+1)-d-1;    //离散化每条路径的权值
    for (int i=1;i<=tot2;i++) p[i].w=lower_bound(d+1,d+tot1+1,p[i].w)-d;
    for (int i=1;i<=q;i++) cin>>Q[i].u>>Q[i].v>>Q[i].k,Q[i].id=i;
    sort(Q+1,Q+q+1);               //将询问的点按照纵坐标从小到大排序
    int rr=1;
    for (int i=1;i<=q;i++){
        while(rr<=tot2&&p[rr].h<=st[Q[i].v]){  //处理每个矩形
            add(p[rr].l,p[rr].w,p[rr].v);
            add(p[rr].r+1,p[rr].w,-p[rr].v);
            rr++;
        }
        ans[Q[i].id]=d[qry(st[Q[i].u],Q[i].k)];
    }
    for (int i=1;i<=q;i++) cout<<ans[i]<<endl;
    return 0;
}
```
