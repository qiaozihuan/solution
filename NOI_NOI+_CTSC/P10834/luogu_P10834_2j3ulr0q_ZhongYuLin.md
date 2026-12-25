题目中有 $n$ 个正方形，有 $n-1$ 个操作，提示我们按操作建立一颗树。具体地，如果矩形 $A$ 和矩形 $B$ 合成了矩形 $C$，$C$ 向 $A,B$ 连边。显然这是一棵二叉树。

类比于整数的异或和，将一个正方形拆成若干个单位小正方形，我们发现：

1. 这个操作符合结合律和交换律。

2. 整个操作过程中的代价与操作顺序无关。显然白色块对答案无影响，将其去除，然后就只剩下黑色块，而黑色块相互等价，显然以任意顺序操作，答案总是不变的。

于是可以使用线段树合并。

容易想到，将正方形分为四块，只研究一块。一种维护答案的方式是每个叶子节点表示当前坐标的答案，但这样就要区间赋值，复杂度不保证。考虑更改维护方式。第 $i$ 个叶子节点表示矩形 $(0,0),(i,i)$ 的面积。这样，我们的复杂度就有了保证。

考虑区间合并。发现左侧区间可能消去一块面积，可能补上一块面积，而情况取决于左侧区间位于的坐标区间，是黑色还是白色，是被右侧区间覆盖了奇数次，还是被右侧区间覆盖了偶数次，维护这个信息即可。


```cpp
#include<bits/stdc++.h>
using namespace std;
using ll=long long;
const int N=2e5+3,V=5e5;
vector<int>e[N];
int a[N],d[N],sz[N];
int ls[N<<2],rs[N<<2],cnt[N<<2],st[N],rt[N];
ll s[N<<2],ans[N];
int n,tot,top;
void add(int u,int v){
    e[u].push_back(v);
    ++d[v];
}
int newNode(){return top?st[top--]:++tot;}
void dlt(int p){st[++top]=p;ls[p]=rs[p]=s[p]=cnt[p]=0;}
void push_up(int p){
    cnt[p]=cnt[ls[p]]+cnt[rs[p]];
    if(cnt[rs[p]]&1)s[p]=s[rs[p]]-s[ls[p]];
    else s[p]=s[rs[p]]+s[ls[p]];
}
void upd(int x,int l,int r,int &p){
    if(!p)p=newNode();
    if(l==r){
        cnt[p]^=1;
        s[p]=1ll*cnt[p]*l*l;
        return;
    }
    int mid=l+r>>1;
    if(x<=mid)upd(x,l,mid,ls[p]);
    else upd(x,mid+1,r,rs[p]);
    push_up(p);
}
int merge(int x,int y,int l,int r){
    if(!x||!y)return x|y;
    if(l==r){
        cnt[x]^=cnt[y];
        s[x]=1ll*cnt[x]*l*l; 
        dlt(y);
        return x;
    }
    int mid=l+r>>1;
    ls[x]=merge(ls[x],ls[y],l,mid);
    rs[x]=merge(rs[x],rs[y],mid+1,r);
    push_up(x);dlt(y);
    return x;
}
void dfs(int x){
    sz[x]=1;
    for(auto y:e[x]){
        dfs(y);
        sz[x]+=sz[y];
    }
}
void solve(int x){
    if(e[x].empty()){
        upd(a[x],1,V,rt[x]);
        return;
    }
    if(e[x].size()!=2)exit(-1);
    int y1=e[x][0],y2=e[x][1];
    if(sz[y1]<sz[y2])swap(y1,y2);
    solve(y1);solve(y2);
    ll k1=s[rt[y1]],k2=s[rt[y2]];
    rt[x]=merge(rt[y1],rt[y2],1,V);
    ll k3=s[rt[x]];
    ans[x]=(k1+k2-k3)>>1;
}
int main(){
    int u,v,w,x,y,z;
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    cin>>n;
    for(int i=1;i<=n;++i)cin>>a[i],a[i]>>=1;
    for(int i=1;i<n;++i){
        cin>>x>>y;
        add(i+n,x);add(i+n,y);
    }
    for(int i=n+1;i<n<<1;++i)
        if(!d[i])dfs(i),solve(i);
    for(int i=n+1;i<n<<1;++i)
        printf("%lld\n",ans[i]*4);
    return 0;
}
```
