动态 dp 板子题。

推荐先做 [【模板】动态 DP（加强版）](https://www.luogu.com.cn/problem/P4751)。

写出转移式：

$$
f_u=\max(a_u,\sum_{v \in V_u}f_v)
$$

其中 $u$ 表示当前节点，$V_u$ 表示 $u$ 的儿子节点集合。

发现转移式只和 $u$ 和 $u$ 的儿子有关，同时 $(\max,+)$ 矩阵乘法可合并。

于是我们重链剖分，将 $u$ 的重儿子表示为 $son_u$，$g_u$ 表示 $u$ 的轻儿子的 $f_u$ 的和，即 $g_u=\sum_{v\in V_u,v\ne son_u} f_v$，于是转移式变为了：

$$
f_u=\max(a_u,f_{son_u}+g_u)
$$

接着写出转移矩阵:

$$
\begin{bmatrix}
   f_{son_u} & 0 
\end{bmatrix}

\begin{bmatrix}
   g_u & -inf \\
   a_u & 0
\end{bmatrix}

=

\begin{bmatrix}
   f_{u} & 0 
\end{bmatrix}
$$

然后使用线段树维护一下就可以了。

**注意：根据矩阵写法可能需要改变左右的合并顺序。**

```
//by be_RISK uid:964876
#include<bits/stdc++.h>
using namespace std;
#define FAST true
#define FIO true
#define DEBUG false
#define break ({break;})
#define continue ({continue;})
#define return(x) ({return x;})
#define int long long
//#define int unsigned int
//#define int __int128
//#define mod
#if DEBUG
bool Memory_start;
void debug();
#endif
#if FIO
void fio(string s,int i=0,string pre=""){
    freopen(((pre+s+(i?to_string(i):""))+".in").c_str(),"r",stdin);
    freopen(((pre+s+(i?to_string(i):""))+".out").c_str(),"w",stdout);
}
#endif
#if FAST
inline int read(){
    char c=getchar();
    int ret=0,f=1;
    while(c<'0'||c>'9'){
        if(c=='-')f=-1;
        c=getchar();
    }
    while(c>='0'&&c<='9'){
        ret=ret*10+c-'0';
        c=getchar();
    }return ret*f;
}
inline void write(int x,int op=0){
    if(x<0)putchar('-'),x=-x;
    stack<char>c;
    while(x>9)c.push(x%10+'0'),x/=10;
    c.push(x%10+'0');
    while(!c.empty())putchar(c.top()),c.pop();
    if(op<0)putchar(' ');
    if(op>0)putchar('\n');
}
#endif

namespace Rimuru{
    const int N=2e5+5,inf=1e16;
    int n,q;
    int a[N];
    vector<int>e[N];
    int siz[N];
    int son[N];
    int dfn[N];
    int nfd[N];
    int low[N];
    int dcnt,rt[N];
    int st[N],ed[N];
    int f[N],g[N];
    int fa[N];
    struct Mat{
        int c[2][2];
        void init(){
            c[0][0]=c[0][1]=c[1][0]=c[1][1]=0;
        }
        friend Mat operator *(Mat x,Mat y){
            Mat ret;ret.init();
            ret.c[0][0]=max(x.c[0][0]+y.c[0][0],x.c[0][1]+y.c[1][0]);
            ret.c[0][1]=max(x.c[0][0]+y.c[0][1],x.c[0][1]+y.c[1][1]);
            ret.c[1][0]=max(x.c[1][0]+y.c[0][0],x.c[1][1]+y.c[1][0]);
            ret.c[1][1]=max(x.c[1][0]+y.c[0][1],x.c[1][1]+y.c[1][1]);
            return ret;
        }
    };
    struct Tree{
        Mat val;
        int ls,rs;
    }tr[N<<1];
    int tcnt;
    void build(int id,int l,int r){
        if(l==r){
            tr[id].val.c[0][0]=g[nfd[l]];
            tr[id].val.c[0][1]=-inf;
            tr[id].val.c[1][0]=a[nfd[l]];
            tr[id].val.c[1][1]=0;
            return;
        }int mid=l+r>>1;
        tr[id].ls=++tcnt;
        tr[id].rs=++tcnt;
        build(tr[id].ls,l,mid);
        build(tr[id].rs,mid+1,r);
        tr[id].val=tr[tr[id].rs].val*tr[tr[id].ls].val;
    }
    void upd(int id,int l,int r,int x){
        if(l==r){
            tr[id].val.c[0][0]=g[nfd[l]];
            tr[id].val.c[0][1]=-inf;
            tr[id].val.c[1][0]=a[nfd[l]];
            tr[id].val.c[1][1]=0;
            return;
        }int mid=l+r>>1;
        if(x<=mid)upd(tr[id].ls,l,mid,x);
        else upd(tr[id].rs,mid+1,r,x);
        tr[id].val=tr[tr[id].rs].val*tr[tr[id].ls].val;
    }
    Mat query(int id,int l,int r,int s,int t){
        if(s<=l&&r<=t)return tr[id].val;
        int mid=l+r>1;
        if(mid<s )return query(tr[id].rs,mid+1,r,s,t);
        if(t<=mid)return query(tr[id].ls,l,mid,s,t);
        return query(tr[id].rs,mid+1,r,s,t)*query(tr[id].ls,l,mid,s,t);
    }
    void dfs1(int u){
        siz[u]=1;
        for(int v:e[u]){
            fa[v]=u;
            dfs1(v);
            siz[u]+=siz[v];
            if(siz[v]>siz[son[u]])son[u]=v;
        }
    }
    void dfs2(int u,int Fa){
        dfn[u]=++dcnt;
        nfd[dfn[u]]=u;
        if(!Fa)Fa=u;st[u]=Fa;
        if(son[u])dfs2(son[u],Fa),ed[u]=ed[son[u]];
        else ed[u]=u;
        for(int v:e[u]){
            if(v==son[u])continue;
            dfs2(v,0);
            g[u]+=f[v];
        }low[u]=dcnt;
        f[u]=max(a[u],f[son[u]]+g[u]);
        if(st[u]==u){
            rt[u]=++tcnt;
            build(rt[u],dfn[u],dfn[ed[u]]);
        }
    }
    void Main(){
        tcnt=dcnt=0;
        n=read(),q=read();
        for(int i=2;i<=n;++i)e[read()].emplace_back(i);
        for(int i=1;i<=n;++i){
            a[i]=read();
            st[i]=ed[i]=f[i]=g[i]=fa[i]=dfn[i]=nfd[i]=
            rt[i]=low[i]=siz[i]=son[i]=0;
        }
        dfs1(1);
        dfs2(1,0);
        int R=rt[st[1]],l=dfn[st[1]],r=dfn[ed[1]];
        Mat w=query(R,l,r,l,r);
        int t=max(w.c[0][0],w.c[1][0]);
        write(t,1);
        while(q--){
            int u=read();
            a[u]=read();
			for(;u;u=fa[st[u]]){
                R=rt[st[u]],l=dfn[st[u]],r=dfn[ed[u]];
				upd(R,l,r,dfn[u]);
				Mat w=query(R,l,r,l,r);
                int t=max(w.c[0][0],w.c[1][0]);
				if(st[u]!=1)g[fa[st[u]]]+=t-f[st[u]];
				f[st[u]]=t;
			}R=rt[st[1]],l=dfn[st[1]],r=dfn[ed[1]];
            Mat w=query(R,l,r,l,r);
            int t=max(w.c[0][0],w.c[1][0]);
            write(t,1);
        }for(int i=1;i<=n;++i){
            e[i].clear();
            st[i]=ed[i]=f[i]=g[i]=fa[i]=dfn[i]=nfd[i]=
            rt[i]=low[i]=siz[i]=son[i]=0;
        }
    }
    void dio(int T=1){
        for(int i=1;i<=T;i++)Main();
#if DEBUG
        debug();
#endif
    }
}
signed main(){return Rimuru::dio(read()),0;}
#if DEBUG
bool Memory_end;
void debug(){
    cerr<<"Time: "<<clock()<<" ms\n";
    cerr<<fixed<<setprecision(6)<<"Memory: "<<abs(&Memory_start-&Memory_end)/1024.0/1024.0<<" MB";
}
#endif
```
