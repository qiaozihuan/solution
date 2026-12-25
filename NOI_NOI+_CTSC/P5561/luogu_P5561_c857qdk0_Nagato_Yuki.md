# Solution
考虑对反串建广义 SAM。可以把题目转化一下，变成求一堆后缀的 LCP，加上一个长度的限制，这个长度限制用 `multiset` 维护就行了。然后这一堆后缀的 LCP ，就是其在反串的 SAM 上对应的点在 parent tree 上的 LCA，我们知道一堆点的 LCA 就是这些点中 dfs 序最小的点和最大的点的 LCA，所以也用一个 `multiset` 存 dfs 序，修改是容易的，每次询问取最小的和最大的点求 LCA 即可。这里用树剖求 LCA，时间复杂度 $\mathcal O(n\log n)$，非常好写。
# Code
```cpp
#include<bits/stdc++.h>
using namespace std;
#define mxn 2000010
#define link(x) sam[x].link
#define len(x) sam[x].len
#define nxt(x) sam[x].nxt
#define id(x) sam[x].id
#define pb push_back
#define I inline
struct node{int nxt[27],link,len;}sam[mxn];
struct oper{int opt,l,r,k;}op[mxn];
int n,q,lst,c,tim,len[mxn],id[mxn],Ans[mxn];
int dfn[mxn],dep[mxn],fa[mxn],top[mxn],son[mxn],sze[mxn];
multiset<int> lenn,dfnn;
int p2[mxn],*pos[mxn];
char p1[mxn],*s[mxn];
vector<int> t[mxn];
// sam 板子
I int insert(int x){
    if(nxt(lst)[x]&&len(nxt(lst)[x])==len(lst)+1)
        {lst=nxt(lst)[x];return lst;}
    int p=lst,u=++c;len(u)=len(p)+1;
    while(p&&!nxt(p)[x])nxt(p)[x]=u,p=link(p);
    if(!p){link(u)=1,lst=u;return u;}
    int q=nxt(p)[x],cl;
    if(len(q)==len(p)+1){link(u)=q,lst=u;return lst;}
    if(p==lst)cl=u;else cl=++c,link(u)=cl;
    sam[cl]=sam[q],len(cl)=len(p)+1,link(q)=cl;
    while(p&&nxt(p)[x]==q)nxt(p)[x]=cl,p=link(p);
    lst=u;return u;
}
// 树剖求 lca
I void dfs1(int u,int f){
    dfn[u]=++tim,sze[u]=1;
    fa[u]=f,id[tim]=u,dep[u]=dep[f]+1;
    for(int v:t[u]){
        dfs1(v,u),sze[u]+=sze[v];
        if(sze[v]>sze[son[u]])son[u]=v;
    }
}
I void dfs2(int u,int Top){
    top[u]=Top;
    if(son[u])dfs2(son[u],Top);
    for(int v:t[u]){
        if(v==fa[u]||v==son[u])continue;
        dfs2(v,v);
    }
}
I int lca(int u,int v){
    u=id[u],v=id[v];
    while(top[u]!=top[v]){
        if(dep[top[u]]<dep[top[v]])v=fa[top[v]];
        else u=fa[top[u]];
    }
    if(dep[u]<dep[v])return u;
    else return v;
}
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    c=1,cin>>n;int lsum=1;
    for(int i=1;i<=n;i++){
        cin>>p1+lsum,lst=1;
        s[i]=p1+lsum-1,pos[i]=p2+lsum-1;
        len[i]=strlen(p1+lsum),lsum+=len[i];
        for(int j=len[i];j;j--)
            pos[i][j]=insert(s[i][j]-'a'+1);
    }
    for(int i=2;i<=c;i++)t[link(i)].pb(i);
    dfs1(1,0),dfs2(1,1),cin>>q;
    int sze=0;
    for(int i=1;i<=q;i++){
        int opt,l,r,k;cin>>opt;
        if(opt==1)
            cin>>k>>l>>r,op[i]={opt,l,r,k},
            lenn.insert(r-l+1),
            dfnn.insert(dfn[pos[k][l]]);
        else
            cin>>k,l=op[k].l,r=op[k].r,k=op[k].k,
            lenn.erase(lenn.find(r-l+1)),
            dfnn.erase(dfnn.find(dfn[pos[k][l]]));
        if(dfnn.size()==0){cout<<0<<'\n';continue;}
        l=*dfnn.begin(),r=*(--dfnn.end()),k=*lenn.begin();
        cout<<min(k,len(lca(l,r)))<<'\n';
    }
    return 0;
}

```

![](https://cdn.luogu.com.cn/upload/image_hosting/dyxjzqx2.png)
