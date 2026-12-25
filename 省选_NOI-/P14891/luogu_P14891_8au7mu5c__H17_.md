## 前言

不会并查集，于是别样的暴力卡常做法，这个做法唯一的优势是内容无脑，**不 Ad-hoc**，常规解法移步其他题解。

## 题目分析

多组询问先把多组去掉，考虑一个树静态下的问题。

考虑 Trink 变换的性质，我们发现一个点有一群儿子，那么这一群儿子在新树会形成一条链。同时我们观察一点节点的子节点，子节点有两类第一类是本身的最左子，第二类是最近的兄弟节点。

于是我们发现了一个重要的性质：一棵树经历第一次 Trink 变换后会变成一个二叉树。同时还有一个容易的性质就是不断变换最后一定形成一个链。

我们继续考虑这个二叉树会变成一个什么链。容易发现根一定是第一个出现的。同时当一个节点有两个孩子，左子一定出现早于右子。具体的，根之后立刻会是左子，然后继续以左子为根进行。左子处理完的时候原来的右子恰好挂在左子树最后一个的后面，然后以右子为根继续。这就是一个二叉树的先序遍历。

考虑点 $u$ 会移动多少次进入不变状态：$u$ 移动 $i$ 步会在 $dfn_{fa_u}+i$ 对应的点下，最后会移动到 $dfn_u-1$ 下。对这个东西查全局最值就是答案。

考虑动态加点，这也相当于在 DFS 序里面动态加点。

我们先考虑插入 $i$ 的时候 $i$ 对应的权值，这个权值是 $dfn_{fa_u}+1\sim dfn_u-1$ 之间被插入的点的数量。如果只需要查询某一个时刻的权值可以直接二维偏序。

但是插入 $i$ 会对一部分点的权值造成影响。具体的，$i$ 到根的链上的点中，如果这个点作为左子出现，那么它的兄弟节点权值增加了 $1$。

考虑如何维护这个东西我们维护一个数据结构，第 $i$ 个点的点权表示 $i$ 在原树上兄弟的点权。也就是相当于做根链的加法，全局查询最值。但是有一个问题就是一个没有被插入的点不应该增加权值，那不妨把数据结构里面所有点权值出使设置为很小的数，如果这个点被插入了在把这个很小的数加回来。

树剖线段树可以做到 $O(n\log^2 n)$，**卡常可以通过**！

听说可以使用 LCT 或者全局平衡二叉树做到 $O(n\log n)$ 但是我不会，我也没写。

## 代码

```cpp
#include<bits/stdc++.h>
#define int unsigned
#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<20,stdin),p1==p2)?EOF:*p1++)
#define putchar push
#define constexpr const
#define get_sib(x) (e[fa[(x)]][e[fa[(x)]][0]==(x)])
#define max(a,b) (((a)<(b))?(b):(a))
using namespace std;
constexpr int N=1e6+5,Inf=N;
char buf[(1<<20)+1],*p1=buf,*p2=buf,pbuf[(1<<20)+1],*pp=pbuf;
__inline void push(const char&c) {
    if(__builtin_expect(pp-pbuf==(1<<20)+1,0)){
        fwrite(pbuf,1,(1<<20)+1,stdout);
        pp=pbuf;
    }
    (*(pp++))=c;
    return;
}
__inline void writeln(int x){
    static int sta[8];
    int top=0;
    sta[0]=x%10,x/=10;
    if(__builtin_expect(x,1))
        sta[top=1]=x%10,x/=10;
    if(__builtin_expect(x,1))
        sta[top=2]=x%10,x/=10;
    if(__builtin_expect(x,1))
        sta[top=3]=x%10,x/=10;
    if(__builtin_expect(x,1))
        sta[top=4]=x%10,x/=10;
    if(__builtin_expect(x,1))
        sta[top=5]=x%10,x/=10;
    if(__builtin_expect(x,1))
        sta[top=6]=x%10,x/=10;
    if(__builtin_expect(x,0))
        sta[top=7]=x%10,x/=10;
    top++;
    if(__builtin_expect(top--,1))
        putchar(sta[top]^48);
    else{
        putchar('\n');
        return;
    }
    if(__builtin_expect(top--,1))
        putchar(sta[top]^48);
    else{
        putchar('\n');
        return;
    }
    if(__builtin_expect(top--,1))
        putchar(sta[top]^48);
    else{
        putchar('\n');
        return;
    }
    if(__builtin_expect(top--,1))
        putchar(sta[top]^48);
    else{
        putchar('\n');
        return;
    }
    if(__builtin_expect(top--,1))
        putchar(sta[top]^48);
    else{
        putchar('\n');
        return;
    }
    if(__builtin_expect(top--,1))
        putchar(sta[top]^48);
    else{
        putchar('\n');
        return;
    }
    if(__builtin_expect(top--,0))
        putchar(sta[top]^48);
    else{
        putchar('\n');
        return;
    }
    putchar('\n');
    return;
}
__inline void flush(){
    fwrite(pbuf,1,pp-pbuf,stdout);
    pp=pbuf;
    return;
}
__inline void read(int&x){
    char ch=getchar();
    x=0;
    while(!isdigit(ch))
        ch=getchar();
    while(isdigit(ch))
        x=(x<<3)+(x<<1)+(ch^48),ch=getchar();
    return;
}
int n,not0,ct[N],e[N][2],son[N],vis[N],dtot,dfn[N],f[N],val[N],dtot_ds,fa[N],dfn_ds[N],top[N],DEP,P,data[N*3][2],siz[N],son_ds[N],ans;
__inline void addseg(int l,int r){
    for(l+=P-1,r+=P+1;;){
        l^=1,r^=1;
        (l&1)&&(data[l][0]++,data[l][1]++);
        (~r&1)&&(data[r][0]++,data[r][1]++);
        data[l>>1][0]=data[l>>1][1]+max(data[l][0],data[l^1][0]);
        data[r>>1][0]=data[r>>1][1]+max(data[r][0],data[r^1][0]);
        if(((l>>=1)^(r>>=1))==1)
            break;
        l^=1,r^=1;
        (l&1)&&(data[l][0]++,data[l][1]++);
        (~r&1)&&(data[r][0]++,data[r][1]++);
        data[l>>1][0]=data[l>>1][1]+max(data[l][0],data[l^1][0]);
        data[r>>1][0]=data[r>>1][1]+max(data[r][0],data[r^1][0]);
        if(((l>>=1)^(r>>=1))==1)
            break;
        l^=1,r^=1;
        (l&1)&&(data[l][0]++,data[l][1]++);
        (~r&1)&&(data[r][0]++,data[r][1]++);
        data[l>>1][0]=data[l>>1][1]+max(data[l][0],data[l^1][0]);
        data[r>>1][0]=data[r>>1][1]+max(data[r][0],data[r^1][0]);
        if(((l>>=1)^(r>>=1))==1)
            break;
    }
    for(l>>=1;l;){
        data[l][0]=max(data[l<<1][0],data[l<<1|1][0])+data[l][1],l>>=1;
        data[l][0]=max(data[l<<1][0],data[l<<1|1][0])+data[l][1],l>>=1;
        data[l][0]=max(data[l<<1][0],data[l<<1|1][0])+data[l][1],l>>=1;
        data[l][0]=max(data[l<<1][0],data[l<<1|1][0])+data[l][1],l>>=1;
        data[l][0]=max(data[l<<1][0],data[l<<1|1][0])+data[l][1],l>>=1;
        data[l][0]=max(data[l<<1][0],data[l<<1|1][0])+data[l][1],l>>=1;
    }
    return;
}
__inline void modify(int x){
    x+=P;
    data[x][0]+=Inf;
    for(x>>=1;x;){
        data[x][0]=data[x][1]+max(data[x<<1][0],data[x<<1|1][0]),x>>=1;
        data[x][0]=data[x][1]+max(data[x<<1][0],data[x<<1|1][0]),x>>=1;
        data[x][0]=data[x][1]+max(data[x<<1][0],data[x<<1|1][0]),x>>=1;
        data[x][0]=data[x][1]+max(data[x<<1][0],data[x<<1|1][0]),x>>=1;
        data[x][0]=data[x][1]+max(data[x<<1][0],data[x<<1|1][0]),x>>=1;
        data[x][0]=data[x][1]+max(data[x<<1][0],data[x<<1|1][0]),x>>=1;
    }
    return;
}
__inline void addchain(int x){
    while(x){
        addseg(dfn_ds[top[x]],dfn_ds[x]);
        x=fa[top[x]];
    }
    return;
}
__inline void add(int x){
    #define lowbit(x) ((x)&(-(x)))
    for(;x<N;x+=lowbit(x))
        f[x]++;
    return;
    #undef lowbit
}
__inline int qry(int x){
    #define lowbit(x) ((x)&(-(x)))
    int ret=0;
    for(;x;x-=lowbit(x))
        ret+=f[x];
    return ret;
    #undef lowbit
}
__inline int qry(int l,int r){
    if(__builtin_expect(l>r,1))
        return 0;
    else
        return qry(r)-qry(l-1);
}
__inline void dfs(int rt){
    stack<int>st;
    vector<int>res;
    st.push(rt);
    int cur=rt;
    while(st.size()){
        cur=st.top();
        st.pop();
        while(cur){
            dfn[cur]=(++dtot);
            res.push_back(cur);
            if(e[cur][1])
                st.push(e[cur][1]);
            cur=e[cur][0];
        }
    }
    for(int i=res.size()-1,u;~i;i--){
        u=res[i];
        siz[u]=siz[e[u][0]]+siz[e[u][1]]+1;
        if(siz[u]!=1)
            son_ds[u]=((siz[e[u][0]]>siz[e[u][1]])?e[u][0]:e[u][1]);
    }
    return;
}
__inline void dfs_chain(int rt){
    stack<pair<int,int> >st;
    int cur,tp;
    st.push({rt,rt});
    while(st.size()){
        cur=st.top().first,tp=st.top().second;
        st.pop();
        while(cur){
            dfn_ds[cur]=(++dtot_ds),top[cur]=tp;
            int sib=get_sib(son_ds[cur]);
            if(sib)
                st.push({sib,sib});
            cur=son_ds[cur];
        }
    }
    return;
}
signed main(){
    read(n);
    n++;
    for(int i=2,mother;i<=n;i++){
        read(mother);
        if(!son[mother]){
            fa[i]=mother;
            e[fa[i]][ct[fa[i]]]=i;
            vis[i]=ct[fa[i]]=1;
        }
        else{
            fa[i]=son[mother];
            (not0?0:(not0=i));
        }
        son[mother]=i;
    }
    for(int i=2;i<=n;i++)
        if(__builtin_expect(!vis[i],1))
            e[fa[i]][ct[fa[i]]]=i,ct[fa[i]]=1;
    if(!not0)
        not0=Inf;
    DEP=__lg(n)+1,P=1<<DEP,dfn[0]=Inf;
    dfs(1),dfs_chain(1);
    add(dfn[1]);
    for(int i=2,sib;i<=n;i++){
        add(dfn[i]);
        sib=get_sib(i);
        if(__builtin_expect(dfn[sib]<dfn[i],0))
            modify(dfn_ds[sib]);
        else
            ans=max(ans,qry(dfn[fa[i]]+1,dfn[i]-1));
        addchain(i);
        writeln(max((signed)(ans),(signed)(data[1][0]-Inf))+(not0<=i));
    }
    flush();
    return 0;
}
```
