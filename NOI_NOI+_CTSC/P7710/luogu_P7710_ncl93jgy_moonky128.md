温馨提示：页面放大 $125\%$ 食用效果更佳，不然下文中的数组下标可能会看得比较难受。

~~没办法，是题解格式要求数组不能出现方括号的。QAQ~~

------------

和 [P5309 [Ynoi2011] 初始化](https://www.luogu.com.cn/problem/P5309)相似，这题是用 dfn 序将树化为序列后进行分块处理，然后利用根号分治思想进行两种不同的的区间修改维护。

先看修改操作。

给定 $a,x,y,z$，把 $a$ 子树内满足 $(dep_i-dep_a) \bmod x=y$ 即 $dep_i\equiv y+dep_a \pmod x$ 的节点权值加 $z$。

先对整棵树搜一遍求 dfn 序，顺便把每个 dfn 序对应的树上深度存下来。

首先是子树转区间的问题，显然可以直接将根节点为 $a$ 的子树对应到 dfn 序列中的 $[dfn_a,dfn_a+size_a-1]$，其中 $size_a$ 为以 $a$ 为根节点的子树结点个数。

求了 dfn 序之后直接在 dfn 序列上弄分块，设块长为 $B1$。

对于散块直接暴力枚举散块内每个块内点的 dfn，然后判断该点的深度是否满足 $ \bmod x=y$，如果满足就直接对该点进行改值，时间复杂度 $O(B1)$。

对于完整块，我们设置一个分治阈值 $B2$。

若 $x\leq B2$，则用数组 $sum1_{blockpos,x,y}$ 表示第 $blockpos$ 个完整块中深度满足 $ \bmod x=y$ 的那**一类结点**的被修改值，然后枚举修改区间内的完整块进行加和维护即可。

此时维护的块数是 $O(\frac{n}{B1})$ 级别的，时间复杂度 $O(\frac{n}{B1})$。

若 $x>B2$，则不难发现此时以 $a$ 为根节点的子树内满足 $dep_i\equiv y+dep_a \pmod x$ 的深度层数是 $O(\frac{n}{B2})$ 级别的，于是考虑对区间内每个满足条件的深度进行维护。

弄一个数组 $sum2_{dep,blockpos}$ 表示在第 $blockpos$ 个完整块中深度为 $dep$ 的结点的被修改值。

此时修改区间内满足条件的 $dep$ 数量是 $O(\frac{n}{B2})$ 级别的，而修改区间内完整块的数量又是 $O(\frac{n}{B1})$ 级别的。

在枚举 $dep$ 的基础上再枚举修改区间内的所有完整块的时间复杂度是 $O(\frac{n^2}{B1\cdot B2})$ 级别的，那还不如直接用 $x\leq B2$ 时的修改方法呢，为了让 $x>B2$ 时修改的时间复杂度更优，我们可以选择将 $sum2_{dep,blockpos}$ 弄成一个差分数组，这样我们就只需要枚举 $dep$ 了，差分修改时间复杂度 $O(1)$，整个修改操作时间复杂度 $O(\frac{n}{B2})$。

------------

单点查询 $a$ 的权值时显然就是将 $sum1$ 和 $sum2$ 中关于 $a$ 的被修改值都找出来然后进行加和就可以了。

首先是 $sum1_{blockpos,x,y}$，显然关于结点 $a$ 的被修改值信息即为 $sum1_{blockpos_a,x,dep_a \bmod x}(x\in[1,B1])$，枚举 $x$ 然后加起来即可。

时间复杂度 $O(B1)$。

然后是 $sum2_{dep,blockpos}$，因为 $sum2$ 是差分数组，所以关于结点 $a$ 的被修改值为 $\sum\limits_{i\in[1,blockpos_a]}sum2_{dep_a,blockpos_i}$。

时间复杂度 $O(\frac{n}{B1})$。

总的时间复杂度是 $O(q\cdot \frac{n}{B1}+q\cdot \frac{n}{B2}+q\cdot (B1+B2))$。

------------

```cpp
#include<bits/stdc++.h>
#define N 300005
#define M 205
#define block 1500
#define B 200
using namespace std;
int n,m,cnt,bh,num;
int dfn[N],sum1[M][M][M],sum2[N][M],dep[N],fir[N],sz[N],L[M],R[M],val[N];
struct E{
    int nex,to;
}e[N];
void add(int,int,int,int,int),dfs(int),ad(int,int),change(int,int,int,int,int);
signed main(){
    scanf("%d%d",&n,&m);
    for(int i=2,a;i<=n;++i)
        scanf("%d",&a),ad(a,i);
    dfn[1]=bh=1,dfs(1),num=(n%block?1:0)+n/block;
    for(int i=1;i<=num;++i)
        L[i]=R[i-1]+1,R[i]=i*block;
    R[num]=n;
    while(m--){
        int op,a,x,y,z;
        scanf("%d%d",&op,&a),a=dfn[a];
        if(op&1)
            scanf("%d%d%d",&x,&y,&z),
            add(a,a+sz[a]-1,x,(dep[a]+y)%x,z);
        else{
            int ans=val[a];
            for(int i=1;i<=B;++i)
                ans+=sum1[(a-1)/block+1][i][dep[a]%i];
            for(int i=1;i<=(a-1)/block+1;++i)
                ans+=sum2[dep[a]][i];
            printf("%d\n",ans);
        }
    }
    return 0;
}
void ad(int a,int b){//
    e[++cnt].nex=fir[a],e[cnt].to=b,fir[a]=cnt;
}
void dfs(int no){//
    sz[dfn[no]]=1;
    for(int i=fir[no],v;i;i=e[i].nex)
        dep[dfn[v=e[i].to]=++bh]=dep[dfn[no]]+1,
        dfs(v),sz[dfn[no]]+=sz[dfn[v]];
}
void add(int l,int r,int x,int y,int z){
    int ll=(l-1)/block+1,rr=(r-1)/block+1;
    if(ll==rr){
        change(l,r,x,y,z);
        return ;
    }
    change(l,R[ll],x,y,z);
    change(L[rr],r,x,y,z);
    if(x<=B)
        for(int i=ll+1;i<rr;++i)
            sum1[i][x][y]+=z;
    else
        for(int i=y;i<=n;i+=x)
            sum2[i][ll+1]+=z,sum2[i][rr]-=z;
}
void change(int l,int r,int x,int y,int z){//
    for(int i=l;i<=r;++i)
        if(dep[i]%x==y)
            val[i]+=z;
}
```
