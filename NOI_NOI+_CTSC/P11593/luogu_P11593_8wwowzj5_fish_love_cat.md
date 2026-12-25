哦我草，真的是好题啊！

main idea：时光倒流 & 二分答案 & 均摊复杂度。

感觉可能确实算是蛮套路的，但这并不影响我确实没想到。  
我题是不是做少了，爆 /ll

---

管你这那的先上个时光倒流，思维路径大概是正难则反。

正难则反的话那你就是从终点倒推，因为身上带的币数量影响路径合法性，所以你要先知道答案。

那注意到答案的合法性有单调性，上二分答案。

注意到没有币可以随机乱走，于是出生点不用管，枚举每一个点试着作为终点，考虑到每次肯定是优先把已经走了的连通块周围一圈抗压能力满足要求的都走了，不断边走边下蛋即可。

注意到这个东西可以类比成，合法能走的地方是一个瓶颈权值不低于某个阈值的连通块，然后不断更新阈值扩大连通块的过程。

上最大生成树的重构树，发现就是每次都是一个子树内所有的点都可以走，然后更新完新阈值以后不断向上跳的过程。

于是每次二分答案都枚举所有叶子作为终点，不断向上跳进行 check，我们有了一个 $O(n^2\log n)$ 的做法。

上一个剪枝，注意到当两个起点走到同一个树上路径的时候，如果连通块大小还没达成结束判定的条件，那么其实这两个出发点是没有差别的。

注意到这两个出发点这个情况下一定存在路径的构造使得相互可达，那就说明这俩出发其实完全没有差别，走到 LCA 位置的时候后续的步骤是一模一样的，成功失败都已注定。

于是我们对于失败的 check 我们把所有遇到的点都打标记，如果从其他的叶子爬上来遇到失败标记就可以直接剪枝了。

那这样容易发现单次答案判定复杂度是线性的，总体 $O(n\log n)$。

---

```cpp
// 21:02
// 哔哔嘟哔嘟哔嘟 哔哔嘟哔嘟哔
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define id(x,y) (x-1)*m+y
#define N 400005
int n,m;
int fa[N];
int find(int x){
    return fa[x]==x?x:fa[x]=find(fa[x]);
}
int a[N];
struct fish{
    int u,v,w;
};
vector<fish>vv;
bool cmp(fish x,fish y){
    return x.w>y.w;
}
vector<int>ve[N];
int t[N];
int siz[N];
bool flg[N];
int fath[N];
bool chk(int u,int x){
    if(a[u]<x)return 0;
    while(x>siz[u]){
        if(flg[u])return 0;
        flg[u]=1;
        if(x-siz[u]>t[fath[u]])
        return 0;
        u=fath[u];
    }
    return 1;
}
bool check(int x){
    memset(flg,0,sizeof flg);
    for(int i=1;i<=n;i++)
    if(chk(id(i,1),x))return 1;
    else if(chk(id(i,m),x))return 1;
    for(int i=1;i<=m;i++)
    if(chk(id(1,i),x))return 1;
    else if(chk(id(n,i),x))return 1;
    return 0;
}
signed main(){
    cin>>n>>m;
    int nn=n*m;
    for(int i=1;i<=n;i++)
    for(int j=1;j<=m;j++){
        fa[id(i,j)]=id(i,j);
        siz[id(i,j)]=1;
        int x;
        cin>>x;
        a[id(i,j)]=x;
    }
    for(int i=nn;i<=(nn<<1);i++)
    fa[i]=i;
    for(int i=2;i<=n;i++)
    for(int j=1;j<=m;j++){
        int u=id(i-1,j);
        int v=id(i,j);
        int w=min(a[u],a[v]);
        vv.push_back({u,v,w});
    }
    for(int i=1;i<=n;i++)
    for(int j=2;j<=m;j++){
        int u=id(i,j);
        int v=id(i,j-1);
        int w=min(a[u],a[v]);
        vv.push_back({u,v,w});
    }
    sort(vv.begin(),vv.end(),cmp);
    for(fish i:vv)
    if(find(i.u)!=find(i.v)){
        nn++;
        ve[nn].push_back(find(i.u));
        ve[nn].push_back(find(i.v));
        siz[nn]=siz[find(i.u)]+siz[find(i.v)];
        fath[find(i.u)]=nn;
        fath[find(i.v)]=nn;
        fa[find(i.u)]=nn;
        fa[find(i.v)]=nn;
        t[nn]=i.w;
    }
    int l=1,r=n*m;
    while(l<r){
        int mid=(l+r+1)>>1;
        if(check(mid))l=mid;
        else r=mid-1;
    }
    cout<<l;
    return 0;
}
```

听说是[类似题](https://www.luogu.com.cn/article/chghkcbi)？[题似类](https://www.luogu.com.cn/article/fkjm14ta)？
