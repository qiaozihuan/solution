## 前言

不错的 DS 题。

来水个题解。

## Description

题面已足够简洁。

## Solution

题面定义的矩阵的 $(1,1)$ 在左下角，为了方便，我们把整个矩形顺时针旋转 $90$ 度，最后再把答案转回来就行。

因为要求的答案不能差分，也不能重复贡献，所以我们只能把询问的三角形拆成若干个**不重叠**的图形计算。

但是一般的拆分又没办法对每个点都计算一遍答案，所以我们可以考虑一些特殊的拆分办法。

比如说倍增。

---

参考下面两个图：

![](https://cdn.luogu.com.cn/upload/image_hosting/6r9f82b3.png)

![](https://cdn.luogu.com.cn/upload/image_hosting/qfm8cavf.png)

我们把询问的边长为 $k$ 的三角形拆成若干个边长为 $2$ 的非负整数次幂的三角形。

剩下的部分可以看作一堆矩形拼起来。

---

先思考三角形怎么预处理。

一个边长为 $2^p$ 的三角形可以拆成两个边长为 $2^{p-1}$ 的三角形，加上没有被覆盖上的一个正方形。

![](https://cdn.luogu.com.cn/upload/image_hosting/3s9zkfts.png)

所以我们还需要额外处理边长为 $2$ 的非负整数次幂的正方形的答案。

这部分是简单的，四个小型的正方形就能拼成大正方形。

---

接下来考虑怎么处理那一坨矩形。

线段树？会多一个 $\log$，复杂度不够优秀。

我们注意到，$k$ 是全局给定的。换句话说，每个询问拆出来的三角形和矩形的样子都长一个样。

我们不妨将这些矩形按照平行于横轴的方向切开，不难发现这样总共会有 $O(\log k)$ 个矩形：

![](https://cdn.luogu.com.cn/upload/image_hosting/30llk6jk.png)

仔细观察一下同一行相邻的两个询问，我们就会发现这其实是个滑动窗口。

所以我们再处理出来每个点向下 $2^p$ 的一条线段的答案，使用单调队列即可。

每个询问把矩形和三角形的答案组合起来，即可计算这部分的答案。

时间复杂度 $O(nm\log \min(n,m))$，空间复杂度 $O(nm\log \min(n,m)+V)$。

---

代码细节特别多，注意精细实现。

## Code

如果你比较敏锐，你可能会发现这个做法的空间非常爆炸。

这时候我们可以想一些别的技巧压缩空间：

- 提前处理的正方形答案在计算三角形答案后就没有用了，可以复用于保存线段答案。
- 在同一行的所有询问，所用到的滑动窗口也都在同一行。因此每次用到的时候计算即可，不需要开个数组全存下来。

大概能卡到 720MB 左右，足以通过本题。

:::info[代码]
```cpp
#include<bits/stdc++.h>
#define inf 0x3f3f3f3f
#define infll 0x3f3f3f3f3f3f3f3f
using namespace std;

int n,m,k;
int a[2002][2002];

struct info{
    int v,cnt;
    info(int _v=-1,int _cnt=0):v(_v),cnt(_cnt){}

    friend info operator+(const info &x,const info &y){
        info ans(max(x.v,y.v),0);
        if(x.v==ans.v) ans.cnt+=x.cnt;
        if(y.v==ans.v) ans.cnt+=y.cnt;
        return ans;
    }
    info &operator+=(const info &other){return *this=*this+other;}
};

info sqr[11][2002][2002],trg[11][2002][2002],qs[11][2002],ans[2002][2002];
int nd[11];

int q[2002],head=1,tail=0;
int bkt[1000002];

void calc(int p,int row){
    if(!nd[p]) return;
    for(int i=m;i>=1;i--){
        while(head<=tail&&q[head]-i>=nd[p]) bkt[sqr[p][row][q[head]].v]-=sqr[p][row][q[head]].cnt,head++;
        while(head<=tail&&sqr[p][row][i].v>sqr[p][row][q[tail]].v) bkt[sqr[p][row][q[tail]].v]-=sqr[p][row][q[tail]].cnt,tail--;
        q[++tail]=i;
        bkt[sqr[p][row][i].v]+=sqr[p][row][i].cnt;
        if(i+nd[p]-1<=m) qs[p][i]={sqr[p][row][q[head]].v,bkt[sqr[p][row][q[head]].v]};
        else qs[p][i]={-1,0};
    }
    while(head<=tail) bkt[sqr[p][row][q[head]].v]-=sqr[p][row][q[head]].cnt,head++;
    head=1,tail=0;
}

int main(){
    cin.tie(0)->sync_with_stdio(false);
    
    cin>>n>>m>>k;

    swap(n,m);
    for(int j=m;j>=1;j--) for(int i=1;i<=n;i++) cin>>a[i][j];

    // for(int i=1;i<=n;i++){
    //     for(int j=1;j<=m;j++) cout<<a[i][j]<<" ";
    //     cout<<"\n";
    // }

    for(int i=1;i<=n;i++) for(int j=1;j<=m;j++) sqr[0][i][j]={a[i][j],1};
    for(int p=1;(1<<p)<=min(n,m);p++){
        for(int i=1;i+(1<<p)-1<=n;i++){
            for(int j=1;j+(1<<p)-1<=m;j++){
                sqr[p][i][j]=sqr[p-1][i][j];
                sqr[p][i][j]+=sqr[p-1][i+(1<<(p-1))][j];
                sqr[p][i][j]+=sqr[p-1][i][j+(1<<(p-1))];
                sqr[p][i][j]+=sqr[p-1][i+(1<<(p-1))][j+(1<<(p-1))];
            }
        }
    }

    for(int i=1;i<=n;i++) for(int j=1;j<=m;j++) trg[0][i][j]={a[i][j],1};
    for(int p=1;(1<<p)<=min(n,m);p++){
        for(int i=1;i+(1<<p)-1<=n;i++){
            for(int j=1;j+(1<<p)-1<=m;j++){
                trg[p][i][j]=sqr[p-1][i][j];
                trg[p][i][j]+=trg[p-1][i+(1<<(p-1))][j];
                trg[p][i][j]+=trg[p-1][i][j+(1<<(p-1))];
            }
        }
    }

    for(int i=1;i<=n;i++) for(int j=1;j<=m;j++) sqr[0][i][j]={a[i][j],1};
    for(int p=1;(1<<p)<=min(n,m);p++){
        for(int i=1;i+(1<<p)-1<=n;i++){
            for(int j=1;j+(1<<p)-1<=m;j++){
                sqr[p][i][j]=sqr[p-1][i][j];
                sqr[p][i][j]+=sqr[p-1][i+(1<<(p-1))][j];
            }
        }
    }

    int tmpk=k;
    for(int p=0;(1<<p)<=min(n,m);p++){
        if(tmpk&(1<<p)){
            tmpk^=(1<<p);
            nd[p]=tmpk;
        }
    }

    for(int i=1;i+k-1<=n;i++){
        int x=0;
        for(int p=0;(1<<p)<=min(n,m);p++) calc(p,i+x),x+=(k&(1<<p));
        for(int j=1;j+k-1<=m;j++){
            int x=0;
            for(int p=0;(1<<p)<=min(n,m);p++){
                if(k&(1<<p)){
                    ans[i][j]+=qs[p][j];
                    // cout<<p<<" "<<j<<" * "<<qs[p][j].v<<" "<<qs[p][j].cnt<<"\n";
                    ans[i][j]+=trg[p][i+x][j+k-x-(1<<p)];
                    x+=(1<<p);
                }
            }
        }
    }

    for(int j=m-k+1;j>=1;j--){
        for(int i=1;i<=n-k+1;i++) cout<<ans[i][j].v<<" ";
        cout<<"\n";
    }
    
    for(int j=m-k+1;j>=1;j--){
        for(int i=1;i<=n-k+1;i++) cout<<ans[i][j].cnt<<" ";
        cout<<"\n";
    }

    # ifdef TakanashiHoshino
    cerr<<"\nUsed time: "<<clock()*1.0/CLOCKS_PER_SEC<<"s.\n";
    # endif
    return 0;
}
```
:::
