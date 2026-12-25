题面的描述让人很容易想到笛卡尔树。对 $h_i$ 建立小根笛卡尔树之后，问题变为每个 $T_i$ 要和它祖先处的一个 $S_i$ 匹配。

这仍然是一个二分图完美匹配问题。利用霍尔定理，我们实际上需要任意 $S_i$ 的集合的子树并中的 $T_i$ 数目不小于该集合本身的大小。

首先，对于两个元素都在 $S$ 中的点集 $F$ 和 $G$，若对于任意 $x\in F$ 和 $y\in G$ 都满足 $x,y$ 没有祖先关系，则 $F\cup G$ 满足霍尔定理要求的条件，等价于 $F$ 和 $G$ 分别满足该条件，因为此时两个子树的并不交。

其次，若存在 $S$ 中的点 $x,y$ 使得 $x$ 是 $y$ 的祖先，且 $x\in G$，$y\notin G$，则集合 $G$ 的限制是没有意义的，因为将 $y$ 加入 $G$ 后，$T_i$ 数目不会增大。

因此你发现，有效的集合一定是一个以 $S$ 中的点为根的子树。换句话说，你需要满足所有以 $S$ 中的点为根的子树中，$T$ 中的点数不小于 $S$ 中的点数。不难发现可以去掉根节点的限制，转化为任意一棵子树中，在 $T$ 内的点数不能小于在 $S$ 内的点数。

考虑维护每个点子树中两个值的差，则每次选择一个在 $x$ 的卡车和在 $y$ 的机场进行匹配时，会导致 $rt\to x$ 的链值加 $1$，$rt\to y$ 的链值减 $1$。你需要保证操作结束后最小差值非负，则 $x$ 不能高于 $1\to y$ 的链上值为 $0$ 的最深的那个点。然后在这条合法的链上贪心地选取卡车标号最小的点进行匹配即可。

需要维护卡车标号的最小值及其位置、以及差值最小值以及最小值最深的位置，同时对差值进行链加、对标号进行单点修改。用树链剖分维护即可。

```cpp
#include<bits/stdc++.h>
#define rep(i,j,k) for(int i=j;i<=k;i++)
#define repp(i,j,k) for(int i=j;i>=k;i--)
#define ls(x) (x<<1)
#define rs(x) ((x<<1)|1)
#define mp make_pair
#define sec second
#define fir first
#define pii pair<int,int>
#define lowbit(i) i&-i
using namespace std;
typedef long long ll;
typedef unsigned long long ull;
const int N=2e5+5,M=6,S=(1<<15)+5,inf=(ll)1e9+7,mo=1e9+7;
const double eps=1e-8;
void read(int &p){
	int x=0,w=1;
	char ch=0;
	while(!isdigit(ch)){
		if(ch=='-')w=-1;
		ch=getchar();
	}
	while(isdigit(ch)){
		x=(x<<1)+(x<<3)+ch-'0';
		ch=getchar();
	}
	p=x*w;
}
int n,m,h[N],s[N],t[N],rt;
struct node{
    int v,pos;
    friend node operator+(node x,node y){
        if(x.v<y.v)return x;
        else if(x.v>y.v)return y;
        else if(x.pos>y.pos)return x;
        else return y;
    }
};
int ch[N][2],dep[N],fa[N],hson[N],sz[N],dfn[N],cntp,nw[N],top[N];
struct seg{
    int tag[N*4];
    node val[N*4],id[4*N];
    void pushup(int x){
        val[x]=val[ls(x)]+val[rs(x)];
        id[x]=id[ls(x)]+id[rs(x)];
    }
    void pushdown(int x){
        val[ls(x)].v+=tag[x],val[rs(x)].v+=tag[x];
        tag[ls(x)]+=tag[x],tag[rs(x)]+=tag[x],tag[x]=0;
    }
    void build(int x,int le,int ri){
        tag[x]=0;
        if(le==ri){
            id[x]=(node){inf,le};
            val[x]=(node){0,le};
            return;
        }
        int mid=(le+ri)>>1;
        build(ls(x),le,mid),build(rs(x),mid+1,ri);
        pushup(x);
    }
    void addid(int x,int le,int ri,int p,int v){
        if(le==ri){
            id[x].v=v;
            return;
        }
        pushdown(x);
        int mid=(le+ri)>>1;
        if(p<=mid)addid(ls(x),le,mid,p,v);
        else addid(rs(x),mid+1,ri,p,v);
        pushup(x);
    }
    void addv(int x,int le,int ri,int ql,int qr,int v){
        if(ql<=le&&qr>=ri){
            tag[x]+=v,val[x].v+=v;
            return;
        }
        pushdown(x);
        int mid=(le+ri)>>1;
        if(ql<=mid)addv(ls(x),le,mid,ql,qr,v);
        if(qr>mid)addv(rs(x),mid+1,ri,ql,qr,v);
        pushup(x);
    }
    node queryid(int x,int le,int ri,int ql,int qr){
        if(ql<=le&&qr>=ri)return id[x];
        pushdown(x);
        node res=(node){inf,0};
        int mid=(le+ri)>>1;
        if(ql<=mid)res=res+queryid(ls(x),le,mid,ql,qr);
        if(qr>mid)res=res+queryid(rs(x),mid+1,ri,ql,qr);
        return res;
    }
    node queryv(int x,int le,int ri,int ql,int qr){
        if(ql<=le&&qr>=ri)return val[x];
        pushdown(x);
        node res=(node){inf,0};
        int mid=(le+ri)>>1;
        if(ql<=mid)res=res+queryv(ls(x),le,mid,ql,qr);
        if(qr>mid)res=res+queryv(rs(x),mid+1,ri,ql,qr);
        return res;
    }
}T;
void dfs1(int x,int f){
    if(!x)return;
    fa[x]=f,dep[x]=dep[f]+1,sz[x]=1;
    dfs1(ch[x][0],x),dfs1(ch[x][1],x);
    sz[x]+=sz[ch[x][0]]+sz[ch[x][1]];
    if(sz[ch[x][0]]>sz[ch[x][1]])hson[x]=0;
    else hson[x]=1;
}
void dfs2(int x,int topp){
    if(!x)return;
    top[x]=topp,dfn[x]=++cntp,nw[cntp]=x;
    dfs2(ch[x][hson[x]],topp),dfs2(ch[x][hson[x]^1],ch[x][hson[x]^1]);
}
void addroad(int x,int v){
    while(x){
        T.addv(1,1,n,dfn[top[x]],dfn[x],v);
        x=fa[top[x]];
    }
}
node queryroad(int x,int y){
    if(dep[x]<dep[y])swap(x,y);
    node res=(node){inf,0};
    while(top[x]!=top[y]){
        res=res+T.queryid(1,1,n,dfn[top[x]],dfn[x]);
        x=fa[top[x]];
    }
    res=res+T.queryid(1,1,n,dfn[y],dfn[x]);
    return res;
}
int ans[N];
int getp(int x){
    while(x){
        node res=T.queryv(1,1,n,dfn[top[x]],dfn[x]);
        if(!res.v)return nw[res.pos];
        x=fa[top[x]];
    }
    return rt;
}
signed main(){
    read(n),read(m);
    rep(i,1,n)
        read(h[i]);
    rep(i,1,m)
        read(s[i]);
    rep(i,1,m)
        read(t[i]);
    stack<int>stk;
    stk.push(0);
    rep(i,1,n){
        int la=0;
        while(!stk.empty()&&h[stk.top()]>h[i])
            la=stk.top(),stk.pop();
        ch[stk.top()][1]=i,ch[i][0]=la;
        stk.push(i);
    }
    rt=ch[0][1];
    dfs1(rt,0),dfs2(rt,rt);
    T.build(1,1,n);
    rep(i,1,m){
        T.addid(1,1,n,dfn[s[i]],i);
        addroad(s[i],-1);
    }
    rep(i,1,m)
        addroad(t[i],1);
    rep(i,1,m){
        int targ=getp(t[i]);
        node res=queryroad(t[i],targ);
        ans[i]=res.v;
        if(ans[i]>n)break;
        addroad(t[i],-1),addroad(nw[res.pos],1);
        T.addid(1,1,n,dfn[s[ans[i]]],inf);
    }
    rep(i,1,m)
        printf("%lld ",ans[i]);
    return 0;
}
```
