# [ICPC 2024 WF] 丝绸之路……与机器人同行！题解

## 题意

给定一个数轴，初始数轴为空。接下来有 $n$ 个操作，操作有两种：

1. 在位置 $x$ 放置一个机器人。
2. 在位置 $x$ 放置一个商店，商店里有 $c$ 元钱。

每一天机器人都可以自由移动，花费为走过的距离。在遇到商店时可以取走里面所有的钱，一个商店只能取一次，问总收益最大是多少。

## 解法

显然每一段路最多被经过两次，那么路有 $5$ 种状态：

0. 不走
1. 向右走
2. 向左走
3. 先向右后向左
4. 先向左后向右

设 $dp_{l,r,x,y}$ 为考虑了第 $l-1$ 条路到第 $r$ 条路的道路状态分配后第 $l-1$ 条道路的状态为 $x$，第 $r$ 条道路的状态为 $y$，第 $l$ 个点到第 $r$ 个点的总收益最大是多少，那么有转移 $dp_{l,r,x,y} \gets \max(dp_{l,r,x,y},dp_{l,m,x,z}+dp_{m+1,r,z,y})$。显然这个转移和选取子区间的方式无关，同时将 $dp_{l,r}$ 当做一个二维的矩阵后，这个转移可以看做一个在 $(\max,+)$ 半环的矩阵乘法，所以这个 dp 可以用类似动态 dp 的方法，在线段树上维护矩阵乘法，由于没有第 $0$ 和 $n+1$ 条路，那么边界的状态只能为 $0$。

现在转移讲完了，由于矩阵的初始化不是很好用文字描述，所以还是直接看代码吧。代码中 `build` 里是对空地的初始化，`upd1` 里是对机器人的初始化，`upd2` 里是对商店的初始化，自己把图画一下后应该很好理解。


## 代码

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll=long long;

namespace {

constexpr int maxn=2e5+5;
constexpr ll NINF=0xc1c1c1c1c1c1c1c1;

int lsh[maxn];
int d[maxn];
tuple<int,int,int> op[maxn];
ll tr[maxn<<2][5][5];

#define lc (p<<1)
#define rc (p<<1|1)
#define mid (l+((r-l)>>1))

void pushup(int p) {
    memset(tr[p],-0x3f,sizeof(tr[p]));
    for(int i=0;i<5;++i)
        for(int k=0;k<5;++k)
            for(int j=0;j<5;++j)
                tr[p][i][j]=max(tr[p][i][j],tr[lc][i][k]+tr[rc][k][j]);
}

void build(int p,int l,int r) {
    if(l==r) {
        memset(tr[p],-0x3f,sizeof(tr[p]));
        tr[p][0][0]=0;
        tr[p][1][1]=-d[l];
        tr[p][2][2]=-d[l];
        tr[p][3][3]=-2*d[l];
        tr[p][4][4]=-2*d[l];
        return;
    }
    build(lc,l,mid);
    build(rc,mid+1,r);
    pushup(p);
}

void upd1(int p,int l,int r,int x) {
    if(l==r) {
        memset(tr[p],-0x3f,sizeof(tr[p]));
        tr[p][0][0]=0;
        tr[p][2][0]=0;
        tr[p][4][1]=-d[l];
        tr[p][0][1]=-d[l];
        tr[p][2][3]=-2*d[l];
        return;
    }
    if(x<=mid) upd1(lc,l,mid,x);
    if(mid<x) upd1(rc,mid+1,r,x);
    pushup(p);
}

void upd2(int p,int l,int r,int x,int v) {
    if(l==r) {
        memset(tr[p],-0x3f,sizeof(tr[p]));
        tr[p][0][0]=0;

        tr[p][1][1]=v-d[l];
        tr[p][3][3]=v-2*d[l];
        tr[p][1][0]=v;
        tr[p][3][0]=v;

        tr[p][0][2]=v-d[l];
        tr[p][0][4]=v-2*d[l];
        tr[p][2][2]=v-d[l];
        tr[p][4][4]=v-2*d[l];

        return;
    }
    if(x<=mid) upd2(lc,l,mid,x,v);
    if(mid<x) upd2(rc,mid+1,r,x,v);
    pushup(p);
}

}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin>>n;
    for(int i=1;i<=n;++i) {
        auto& [t,x,c]=op[i];
        cin>>t>>x;
        lsh[i]=x;
        if(t==2) cin>>c;
    }
    sort(lsh+1,lsh+n+1);
    for(int i=1;i<n;++i) d[i]=lsh[i+1]-lsh[i];

    build(1,1,n);
    for(int i=1;i<=n;++i) {
        auto& [t,x,c]=op[i];
        x=lower_bound(lsh+1,lsh+n+1,x)-lsh;
        if(t==1) upd1(1,1,n,x);
        else upd2(1,1,n,x,c);
        cout<<tr[1][0][0]<<'\n';
    }
}

```
