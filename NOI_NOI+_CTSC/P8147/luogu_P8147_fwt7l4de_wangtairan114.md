[题目传送门](https://www.luogu.com.cn/problem/P8147)

## 题意
给定 $n$ 个模式串 $s_i$，有权值 $v_i$。

有 $m$ 次询问，每次给字符串 $s$，问 $cnt_i\times v_i$ 权值 $k$ 大值。其中 $cnt_i$ 表示 $s_i$ 在 $S$ 中的出现次数。

多模匹配的题考虑建 ACAM。我们发现，我们其实更关心 $S$ 在匹配后到达的节点，因为这些节点被遍历时会对其到根的链上 $cnt$ 整体加一。

我们考虑把这些节点拉出来单独建虚树。虚树上每一条边对应原图上的一条链。这条链上的 $cnt$ 与关键点相同。于是我们只关心 $v$ 的大小关系。

具体地，我们可以二分答案，并对每条链上的 $cnt$ 求出对应 $v$ 的范围，方便用可持久化线段树求出链上在范围内的点的个数。换而言之，我们需要在 fail 树上维护 $v$ 值域上的可持久化线段树。

实现起来没什么细节。

## 代码
```
#include <bits/stdc++.h>
using namespace std;
#define INF 0x3f3f3f3f3f3f3f3fll
#define IINF 0x3f3f3f3f
#define DINF 100000
#define ll long long
#define sc scanf
#define pr printf
#define v1 first
#define v2 second
#define lowbit(x) ((x)&(-(x)))
const int N=5e5+5;
namespace seg {
#define lson son[k][0],l,mid
#define rson son[k][1],mid+1,r
#define mid ((l+r)>>1)
    int son[N<<5][2];
    int val[N<<5];
    int cnt=0;
    void push_up(int k) {
        val[k]=val[son[k][0]]+val[son[k][1]];
    }
    void modify(int lst,int &k,int l,int r,const int lbor,int va) {
        if (!k)k=++cnt;
        if (l==r) {
            val[k]=val[lst]+va;
            return;
        }
        if (mid>=lbor) {
            modify(son[lst][0],lson,lbor,va);
            son[k][1]=son[lst][1];
        }
        else {
            modify(son[lst][1],rson,lbor,va);
            son[k][0]=son[lst][0];
        }
        push_up(k);
    }
    int query(int k,int l,int r,const int lbor,const int rbor) {
        if (lbor>rbor)return 0;
        if (!k)return 0;
        if (lbor<=l&&r<=rbor)return val[k];
        int ans=0;
        if (mid>=lbor)ans+=query(lson,lbor,rbor);
        if (mid<rbor)ans+=query(rson,lbor,rbor);
        return ans;
    }
#undef lson
#undef rson
#undef mid
}
const int M=5e5+5;
string s[N],t[N];
int son[M][4];
int fail[M];
int a[N];
int num[N];
int dfn[M],fa[M],sn[M],sz[M],top[M],dep[M];
int cnt;
int fa2[M];
vector<int> g[M],v[M];
vector<pair<pair<int,int>,int>> ph;
bool cmp(int x,int y){return dfn[x]<dfn[y];}
int rt[M];
int mx;
void dfs(int k,int f) {
    fa[k]=f;
    // dfn[k]=++cnt;
    if (k) {
        dep[k]=dep[f]+1;
        rt[k]=rt[fa[k]];
        for (auto y:g[k]) {
            int tmp=0;
            seg::modify(rt[k],tmp,0,mx,y,1);
            rt[k]=tmp;
        }
    }
    sz[k]=1;
    for (auto y:v[k]) {
        dfs(y,k);
        sz[k]+=sz[y];
        if (!sn[k]||sz[sn[k]]<sz[y])sn[k]=y;
    }
}
void dfs2(int k,int tp) {
    top[k]=tp;
    dfn[k]=++cnt;
    if (sn[k])dfs2(sn[k],tp);
    for (auto y:v[k]) {
        if (y==sn[k])continue;
        dfs2(y,y);
    }
}
int lca(int x,int y) {
    while (top[x]!=top[y]) {
        if (dep[top[x]]<dep[top[y]])swap(x,y);
        x=fa[top[x]];
    }
    if (dep[x]>dep[y])swap(x,y);
    return x;
}
int tot;
void get_fail() {
    queue<int> q;
    for (int i=0; i < 4; i++)if (son[0][i])q.push(son[0][i]);
    while (q.size()) {
        int x=q.front();
        q.pop();
        for (int i=0; i < 4; i++) {
            if (son[x][i])fail[son[x][i]]=son[fail[x]][i],q.push(son[x][i]);
            else son[x][i]=son[fail[x]][i];
        }
    }
}
int rd[M];
bool check(int mid,int lim) {
    int cnt=0;
    for (auto y:ph) {
        cnt+=seg::query(rt[y.v1.v2],0,mx,(mid+y.v2-1)/y.v2,mx);
        if (y.v1.v1>=0)cnt-=seg::query(rt[y.v1.v1],0,mx,(mid+y.v2-1)/y.v2,mx);
    }
    return cnt>=lim;
}
int main() {
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    int n,m;
    cin>> n>>m;
    for (int i=1; i <= n; i++) {
        cin>>s[i]>>a[i];
        mx=max(mx,a[i]);
        int now=0;
        for (int j=0; j < s[i].size(); j++) {
            if (!son[now][s[i][j]-'a'])son[now][s[i][j]-'a']=++tot;
            now=son[now][s[i][j]-'a'];
        }
        g[now].push_back(a[i]);
    }
    get_fail();
    for (int i=1; i <= tot; i++)v[fail[i]].push_back(i);
    dfs(0,0);
    dfs2(0,0);
    memset(fa2,-1,sizeof(fa2));
    for (int i=1,lim; i <= m; i++) {
        cin>> t[i]>>lim;
        int now=0;
        vector<int> vv;
        for (int j=0; j < t[i].size(); j++) {
            now=son[now][t[i][j]-'a'],vv.push_back(now);
                num[now]++;
        }
        sort(vv.begin(),vv.end(),cmp);
        auto yy=unique(vv.begin(),vv.end());
        vv.erase(yy,vv.end());
        ph.clear();
        int sz=vv.size();
        for (int j=1; j < sz; j++) vv.push_back(lca(vv[j],vv[j-1]));
        sort(vv.begin(),vv.end(),cmp);
        yy=unique(vv.begin(),vv.end());
        vv.erase(yy,vv.end());
        for (int j=1; j < vv.size(); j++) {
            fa2[vv[j]]=lca(vv[j-1],vv[j]);
            rd[fa2[vv[j]]]++;
        }
        queue<int> q;
        for (auto y:vv) if (!rd[y])q.push(y);
        while (q.size()) {
            int x=q.front();
            q.pop();
            if (fa2[x]==-1)continue;
            num[fa2[x]]+=num[x];
            rd[fa2[x]]--;
            if (!rd[fa2[x]])q.push(fa2[x]);
        }
        for (auto y:vv) ph.push_back({{fa2[y],y},num[y]});
        int l=0,r=1e9;
        while (l<r) {
            int mid=(l+r)>>1;
            if (check(mid+1,lim))l=mid+1;
            else r=mid;
        }
        for (auto y:vv)num[y]=0,rd[y]=0,fa2[y]=-1;
        pr("%d\n",l);
    }
    return 0;
}
```
