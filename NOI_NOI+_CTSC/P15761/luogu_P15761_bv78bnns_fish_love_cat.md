不是，没有立马想到 sum hash，那咋办。

---

考虑 sum hash，每个颜色我们映射一个随机值，容易发现此时颜色不相同的链上的权值和相同的概率非常低，于是判断是否合法直接算链和就好。

二分答案，每次检验的时候只考虑低于答案的颜色贡献，考虑主席树按颜色从小到大加点。

链和可以直接拍成差分形式，插入的时候改成子树增加即可，树剖下来主席树维护区间加。

于是时间复杂度 $O(n\log^2 n)$ 做完了。

~~代码咕了。~~  
现在有了。

```cpp
#include<bits/stdc++.h>
#define int unsigned long long
#define N 1000005
using namespace std;
mt19937_64 rng(chrono::steady_clock::now().time_since_epoch().count());
int hsh[N];
int a[N];
int rt[N];
struct his_tr{
    int lz[(N<<5)+10];
    int tr[(N<<5)+10];
    int ls[(N<<5)+10];
    int rs[(N<<5)+10];
    int top=0;
    int cop(int x){
        int ret=++top;
        tr[ret]=tr[x];
        ls[ret]=ls[x];
        rs[ret]=rs[x];
        lz[ret]=lz[x];
        return ret;
    }
    void pushup(int x,int l,int r){
        tr[x]=tr[ls[x]]+tr[rs[x]]+lz[x]*(r-l+1);
    }
    int build(int a[],int l,int r){
        int x=++top;
        if(l==r){
            tr[x]=a[l];
            return x;
        }
        int mid=(l+r)>>1;
        ls[x]=build(a,l,mid);
        rs[x]=build(a,mid+1,r);
        pushup(x,l,r);
        return x;
    }
    int upd(int x,int l,int r,int L,int R,int v){
        x=cop(x);
        if(L<=l&&r<=R){
            tr[x]+=v*(r-l+1);
            lz[x]+=v;
            return x;
        }
        int mid=(l+r)>>1;
        if(L<=mid)ls[x]=upd(ls[x],l,mid,L,R,v);
        if(R>mid)rs[x]=upd(rs[x],mid+1,r,L,R,v);
        pushup(x,l,r);
        return x;
    }
    int qry(int x,int l,int r,int L,int R,int tag=0){
        if(L<=l&&r<=R){
            return tr[x]+tag*(r-l+1);
        }
        int mid=(l+r)>>1;
        int ret=0;
        if(L<=mid)ret+=qry(ls[x],l,mid,L,R,tag+lz[x]);
        if(mid<R)ret+=qry(rs[x],mid+1,r,L,R,tag+lz[x]);
        return ret;
    }
}tr;
int dfn[N],dfnn;
vector<int>ve[N];
int l[N],r[N];
vector<int>t[N];
int mi[25][N];
int get(int u,int v){
    if(dfn[u]<dfn[v])return u;
    return v;
}
void dfs(int x,int fa){
    dfn[x]=++dfnn;
    mi[0][dfn[x]]=fa;
    for(int i:ve[x])
    if(i!=fa)dfs(i,x);
    l[x]=dfn[x];
    r[x]=dfnn;
}
int lca(int u,int v){
    if(u==v)return u;
    u=dfn[u],v=dfn[v];
    if(u>v)swap(u,v);
    int g=__lg(v-u);
    return get(mi[g][u+1],mi[g][v-(1<<(g))+1]);
}
int pwp[N];
signed main(){
    int n;
    cin>>n;
    for(int i=1;i<n;i++){
        int u,v;
        cin>>u>>v;
        ve[u].push_back(v);
        ve[v].push_back(u);
    }
    for(int i=1;i<=n;i++){
        int x;
        cin>>x;
        pwp[i]=x;
        t[x].push_back(i);
    }
    dfs(1,0);
    for(int i=1;i<=20;i++)
    for(int j=1;j+(1<<i)-1<=n;j++)
    mi[i][j]=get(mi[i-1][j],mi[i-1][j+(1<<(i-1))]);
    int lst=0;
    lst=rt[0]=tr.build(a,1,n);
    for(int i=1;i<=n;i++)
    hsh[i]=rng();
    for(int i=1;i<=n;i++){
        for(int j:t[i])
        lst=tr.upd(lst,1,n,l[j],r[j],hsh[i]);
        rt[i]=lst;
    }
    int q;
    cin>>q;
    while(q--){
        int u1,v1,u2,v2;
        cin>>u1>>v1>>u2>>v2;
        int l1=lca(u1,v1);
        int l2=lca(u2,v2);
        int vl1=pwp[l1];
        int vl2=pwp[l2];
        u1=dfn[u1];
        v1=dfn[v1];
        l1=dfn[l1];
        u2=dfn[u2];
        v2=dfn[v2];
        l2=dfn[l2];
        int l=0,r=n;
        while(l<r){
            int mid=(l+r+1)>>1;
            if(rt[mid]==0){
                l=mid;
                continue;
            }
            int qwq1=tr.qry(rt[mid],1,n,u1,u1)+tr.qry(rt[mid],1,n,v1,v1)-2*tr.qry(rt[mid],1,n,l1,l1)+(vl1<=mid?hsh[vl1]:0);
            int qwq2=tr.qry(rt[mid],1,n,u2,u2)+tr.qry(rt[mid],1,n,v2,v2)-2*tr.qry(rt[mid],1,n,l2,l2)+(vl2<=mid?hsh[vl2]:0);
            if(qwq1==qwq2)l=mid;
            else r=mid-1;
        }
        cout<<l<<'\n';
    }
    return 0;
}
// 埋在魔导具内的魔术式，绝非门外汉所能轻易解读的东西。
// 相信路易斯当时是这么想的。

// 偏偏菲利克斯不仅发现了胸针内埋入的追踪术式，还直接把胸针给破坏掉。
// 再主张说是不小心弄坏的。

// 路易斯隐瞒自己埋入追踪魔术式的事情，
// 菲利克斯隐瞒自己理解这点并破坏胸针的事情，
// 双方都摆出一副互不知情的态度，彬彬有礼地装傻。
```

哈希写炸被撞飞了那咋办！  
怎么有笨蛋需要重学哈希！
