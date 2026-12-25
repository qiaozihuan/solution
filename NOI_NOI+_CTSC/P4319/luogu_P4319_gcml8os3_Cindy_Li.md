~~累了写个板子活动手指~~。

板题，线段树分治 + LCT 维护 MST，不会其中任意一个的建议去学习。

可以先做一下 LCT 维护加边 MST 的模板 [P4172 [WC2006] 水管局长](https://www.luogu.com.cn/problem/P4172)。

存在时间是一段区间的显然可以用线段树分治转化成只有加边和撤销，注意撤销和删边是不同的，“删边”需要考虑删除后对形态的影响，而“撤销”不用。

分治到一个节点时加边，递归子节点后撤销。

到达叶子节点时输出答案，注意要输出边权和 $+1$。

一个少写几行代码的方法：把原来的边当作存在时间 $[1,32766]$，这样就统一了（但显然会增大常数）。

```c++
#include <bits/stdc++.h>
using namespace std;
#define rep(i,x,y) for(int i=x;i<=y;i++)
#define per(i,x,y) for(int i=x;i>=y;i--)
#define REPG(i,g,x) for(int i=g.head[x];~i;i=g.edge[i].nxt)
#define LL long long

template<class T>
inline void read(T &x){
    T s=0,f=1;char c=getchar();
    for(;!isdigit(c);c=getchar()) if(c=='-') f=-1;
    for(;isdigit(c);c=getchar()) s=s*10+c-'0';
    x=s*f;
}

const int N=4e5+5;
const int DAY=32766;
// const int DAY=4;
int n,m;
struct edge{
    int u,v,w,l,r;
}e[N];

// LCT 维护 MST 时会新建点把边权变成点权
int val[N];
namespace lct{
    int mxp[N],ch[N][2],rev[N],fa[N];
    inline bool isroot(int x){
        return ch[fa[x]][0]!=x && ch[fa[x]][1]!=x;
    }
    inline bool locate(int x){
        return ch[fa[x]][1]==x;
    }
    inline void pushr(int x){
        swap(ch[x][0],ch[x][1]);
        rev[x]^=1;
    }
    inline void pushdown(int x){
        if(rev[x]) {
            if(ch[x][0]) pushr(ch[x][0]);
            if(ch[x][1]) pushr(ch[x][1]);
            rev[x]=0;
        }
    }
    inline void pushup(int x){
        mxp[x]=x;
        rep(o,0,1) if(val[mxp[ch[x][o]]]>val[mxp[x]]) 
            mxp[x]=mxp[ch[x][o]];
    }
    inline void rotate(int x){
        int y=fa[x],z=fa[y],sid=locate(x);
        if(!isroot(y)) ch[z][locate(y)]=x;
        fa[x]=z,fa[y]=x;
        ch[y][sid]=ch[x][sid^1];
        if(ch[x][sid^1]) fa[ch[x][sid^1]]=y;
        ch[x][sid^1]=y;
        pushup(y),pushup(x);
    }
    inline void DOWN(int x){
        if(!isroot(x)) DOWN(fa[x]);
        pushdown(x);
    }
    inline void splay(int x){
        DOWN(x);
        while(!isroot(x)){
            int y=fa[x];
            if(!isroot(y)) rotate(locate(y)==locate(x)?y:x);
            rotate(x);
        }
        pushup(x);
    }
    inline void access(int x){
        for(int y=0;x;y=x,x=fa[x])
            splay(x),ch[x][1]=y,pushup(x);
    }
    inline void makeroot(int x){
        access(x),splay(x);
        pushr(x);
    }
    inline int findroot(int x){
        access(x),splay(x);pushdown(x);
        while(ch[x][0]) x=ch[x][0],pushdown(x);
        return splay(x),x;
    }
    inline void split(int x,int y){
        makeroot(x),access(y);
        splay(x);
    }
    inline void link(int x,int y){
        makeroot(x),splay(y),fa[x]=y;
    }
    inline void cut(int x,int y){
        split(x,y);
        fa[y]=ch[x][1]=0;
        pushup(x);
    }
    inline int query(int x,int y){
        split(x,y);
        return mxp[x];
    }
    inline bool inone(int x,int y){
        makeroot(x);
        return findroot(y)==x;
    }
}

namespace seg{
    int tot;
    int ls[N],rs[N];
    vector<int> vec[N];
    vector<int> st;
    const int FLG=20897678;
    inline int build(int l,int r){
        int x=++tot;
        if(l==r) return x;
        int mid=(l+r)>>1;
        ls[x]=build(l,mid);
        rs[x]=build(mid+1,r);
        return x;
    }
    inline void ins(int x,int l,int r,int s,int t,int id){
        if(l>=s && r<=t){
            vec[x].push_back(id);
            return;
        }
        int mid=(l+r)>>1;
        if(s<=mid) ins(ls[x],l,mid,s,t,id);
        if(t>mid) ins(rs[x],mid+1,r,s,t,id);
    }
    LL res;
    inline void solve(int x,int l,int r){
        st.push_back(FLG);
        for(auto id:vec[x]){
            int u=e[id].u,v=e[id].v,w=e[id].w;
            if(lct::inone(u,v)){
                int pre=lct::query(u,v);
                if(val[pre]<w) continue;
                lct::cut(e[pre-n].u,pre),lct::cut(e[pre-n].v,pre);
                res-=val[pre];
                st.push_back(pre-n);
            }
            lct::link(u,id+n),lct::link(v,id+n);
            res+=w;
            st.push_back(-id);
        }
        if(l==r) printf("%lld\n",res+1);
        else{
            int mid=(l+r)>>1;
            solve(ls[x],l,mid),solve(rs[x],mid+1,r);
        }
        while(st.back()!=FLG){
            int id=st.back();
            if(id>0){
                lct::link(e[id].u,id+n),lct::link(e[id].v,id+n);
                res+=val[id+n];
            }else{
                id=-id;lct::cut(e[id].u,id+n),lct::cut(e[id].v,id+n);
                res-=val[id+n];
            }
            st.pop_back();
        }
        st.pop_back();
    }
}

int main(){
    read(n);
    rep(i,1,n-1){
        read(e[i].u),read(e[i].v),read(e[i].w);
        e[i].l=1,e[i].r=DAY;val[i+n]=e[i].w;
    }
    read(m);
    rep(i,n,n+m-1) {
        read(e[i].u),read(e[i].v),read(e[i].w);
        read(e[i].l),read(e[i].r);val[i+n]=e[i].w;
    }
    m+=n-1;
    seg::build(1,DAY);
    rep(i,1,m) seg::ins(1,1,DAY,e[i].l,e[i].r,i);
    seg::solve(1,1,DAY);
    return 0;
}
```
