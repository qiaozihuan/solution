## 前言

为什么其他题解明明说 $O(\alpha(x))$ 但是代码都不写按秩合并的部分导致全是 $O(\log x)$。

## 题目分析

这个题相当于考虑被询问的位置可以换到的最优的位置。考虑把可以换位用边连起来建一个图，求的就是当前联通块内最小值和最大值。于是有一种暴力并查集维护可达性的做法 $O(nq\alpha(n))$。**因此，下文所有连边都是用并查集维护，否则边数就会直接爆炸。**

显然我们需要优化建图的过程。这虽然是区间对区间连边，但不是任意两点之间连接，是对应位置连边，所以不能线段树优化建图。考虑一个非常神秘的 trick 就是把类似于 ST 表的东西倒着用。

为什么说这个可以 ST 表倒着用来优化？我们先考虑普通的 ST 表做 RMQ。首先第一个性质就是可以重复贡献，这里重复连边也是没有影响的。第二个性质就是需要能合并两个小区间，这里你发现大区间之间连边可以下放到两个小区间。

你对两个区间连边的时候把这两个区间分别类似 ST 表查询一样拆成两部分分别操作（这部分对标 ST 表查询）。

此时如果询问可以在所有操作结束之后进行的话就非常友好了，因为可以从大区间一点点往下下放，这部分操作次数是 $O(n\log n)$（这部分可以对标 ST 表的预处理）。

相当于 $O(1)-O(n\log n)$ 次操作内完成了这个过程。

问题来了，查询需要实时进行，但是我们不能每次都全局下放。所以这里我们类似记忆化搜索尝试每次合并时动态下放，如果发现这部分已经下放过了就跳过。

这样总共会合并 $O(n\log n+q)$ 次，总时间复杂度 $O((n\log n+q)\alpha(n))$。

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
constexpr int N=2e5+1,B=18;
int n,q,maxv[N],minv[N];
struct DSU{
    int fa[N],siz[N];
    void init(int n){
        for(int i=0;i<=n;i++)
            fa[i]=i,siz[i]=1;
        return;
    }
    int findfa(int u){
        return fa[u]==u?u:(fa[u]=findfa(fa[u]));
    }
    void merge(int x,int y,int fl){
        x=findfa(x),y=findfa(y);
        if(x==y)
            return;
        if(siz[x]<siz[y])
            swap(x,y);
        if(fl)
            maxv[x]=max(maxv[x],maxv[y]),
            minv[x]=min(minv[x],minv[y]);
        fa[y]=x,siz[x]+=siz[y];
        return;
    }
}dsu[B];
void merge(int x,int y,int k){
    x=dsu[k].findfa(x),y=dsu[k].findfa(y);
    if(x==y)
        return;
    if(k)
        merge(x,y,k-1),merge(x+(1<<(k-1)),y+(1<<(k-1)),k-1);
    return dsu[k].merge(x,y,!k);
}
string program(){
    cin.tie(nullptr)->ios::sync_with_stdio(0);
    cin>>n>>q;
    for(int i=0;i<B;i++)
        dsu[i].init(n);
    for(int i=1;i<=n;i++)
        maxv[i]=minv[i]=i;
    for(int o,x,l,r,len;q;q--){
        cin>>o;
        if(o==1){
            cin>>x;
            x=dsu[0].findfa(x);
            println("{} {}",minv[x],maxv[x]);
        }
        else{
            cin>>l>>r>>len;
            int length=__lg(len);
            merge(l,r,length),merge(l+len-(1<<length),r+len-(1<<length),length);
        }
    }
    return"H17";
}
string H17=program();
int main(){
    return 0;
}
```
