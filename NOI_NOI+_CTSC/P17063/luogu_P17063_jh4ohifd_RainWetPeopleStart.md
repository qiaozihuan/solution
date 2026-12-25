首先考虑对序列进行分块，块长为 $B$。

这样我们可以预处理 $t_{i,j}$ 表示去掉第 $i$ 个块和第 $j$ 个块对应哪个位置。

查询时只要把这两个块的信息补上即可。

考虑如何高效求 $t$，这本质是一个“缺二分治”问题。

对于一般的“缺二分治”问题，做法是使用分治将问题拆成两个“缺一分治”问题，最后合并。

考虑能不能使用类似的思路。

下面假设有 $m$ 个块，并且加入一个数对应题目中的加入对应编号的块的操作。

假设 $\operatorname{Divide}(l,r)$ 表示当前已经加入了 $[1,l],[r+1,m]$，正在处理左右端点都在 $l,r$ 之中的 $t$。

我们取中点 $mid$，对于左右端点在 $[l,mid]$，$[mid+1,r]$ 中的询问，用以下流程解决。

- 加入 $[mid+1,r]$，调用 $\operatorname{Divide}(l,mid)$，最后撤销刚才的加入操作。

- 加入 $[l,mid]$，调用 $\operatorname{Divide}(mid+1,r)$，最后撤销刚才的加入操作。

对于跨过 $mid$ 的操作，因为在本题中合并两部分的成本大，所以需要换一种方式。

假设 $\operatorname{Divide2}(l_1,r_1,l_2,r_2)$ 表示处理左端点在 $[l_1,r_1]$，右端点在 $[l_2,r_2]$ 中的 $t$。

对于 $\operatorname{Divide2}$ 的递归流程，与 $\operatorname{Divide}$ 类似，只不过是划分为了四个部分去求解。

对于 $\operatorname{Divide2}$ 加入了多少个数，可以用 $T(n)=4T(\dfrac{n}{2})+3n$ 表示。（如果不理解 $3n$ 怎么来的可以看代码）

由主定理可得 $T(n)=O(n^2)$。

这样 $\operatorname{Divide}$ 加入了多少个数可以用 $S(n)=2S(\dfrac{n}{2})+O(n^2)$ 表示，可得 $S(n)=O(n^2)$。

这样求 $t$ 的代价就是 $O((\dfrac{n}{B})^2B)$，询问的代价是 $O(nB)$。取 $B=\sqrt n$ 得总代价 $O(n\sqrt n)$，做完了。

:::info[代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
int add(int id,int col);
bool flag=0;
const int N=1e5+10,B=200;
int bel[N],L[N],R[N];
int to[N/B+10][N/B+10];
void divide2d(int l1,int r1,int l2,int r2,int o){
    if(l1>r1||l2>r2) return ;
    if(l1==r1&&l2==r2) return to[l1][l2]=o,void();
    int m1=(l1+r1)>>1,m2=(l2+r2)>>1;
    int lo=o,ro=o;
    if(l1!=r1){
        for(int i=L[l1];i<=R[m1];i++) ro=add(ro,i);
        for(int i=L[m1+1];i<=R[r1];i++) lo=add(lo,i);
    }
    int llo=lo,lro=lo,rlo=ro,rro=ro;
    if(l2!=r2){
        for(int i=L[l2];i<=R[m2];i++) lro=add(lro,i),rro=add(rro,i);
        for(int i=L[m2+1];i<=R[r2];i++) llo=add(llo,i),rlo=add(rlo,i);
    }
    divide2d(l1,m1,l2,m2,llo);divide2d(l1,m1,m2+1,r2,lro);
    divide2d(m1+1,r1,l2,m2,rlo);divide2d(m1+1,r1,m2+1,r2,rro);
}
void divide(int l,int r,int o){
    if(l==r) return to[l][l]=o,void();
    int mid=(l+r)/2;
    int lo=o,ro=o;
    for(int i=L[l];i<=R[mid];i++) ro=add(ro,i);
    for(int i=L[mid+1];i<=R[r];i++) lo=add(lo,i);
    divide(l,mid,lo);divide(mid+1,r,ro);
    divide2d(l,mid,mid+1,r,o);
}
void init(int n){
    for(int i=1;i<=n;i++) bel[i]=(i-1)/B+1;
    for(int i=1;i<=bel[n];i++) L[i]=(i-1)*B+1,R[i]=min(i*B,n);
    divide(1,bel[n],1);
}
int solve(int n,int x,int y){
    if(!flag) init(n),flag=1;
    if(x>y) swap(x,y);
    int bx=bel[x],by=bel[y];
    int t=to[bx][by];
    if(bx==by){
        for(int i=L[bx];i<=R[by];i++)if(i!=x&&i!=y)t=add(t,i);
    }else{
        for(int i=L[bx];i<=R[bx];i++)if(i!=x)t=add(t,i);
        for(int i=L[by];i<=R[by];i++)if(i!=y)t=add(t,i);
    }return t;
}
```
:::
