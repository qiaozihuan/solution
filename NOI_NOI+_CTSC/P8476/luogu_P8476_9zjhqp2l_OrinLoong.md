纪念一下我在[巨佬](https://www.luogu.com.cn/user/28313)的大力帮助下过掉的高妙线段树优化 dp。  
首先考虑最暴力的做法： $O(NV^2)$ 的 dp 是这样的：设 $dp_{i,j}$ 表示考虑到第 $i$ 个人，$B_i$ 填 $j$ 时的最小代价，不难得出转移柿子：  
$dp_{i,j}=\min_{k=j}^{A_{i_{max}}}dp_{i-1,k}+calc(i)$，  
其中 $calc(i)$ 表示这一位上的代价。  
（什么你问我这个题为什么是 dp？分析无后效性子结构等等，长得还是很像线性 dp 的吧）  
这个做法可以让我们获得一颗鸭蛋。不过有一个很 naive 的明显优化：每次取 min 的过程其实是在取后缀最小值，所以加个后缀和优化，就能做到 $O(NV)$ 拿下 15pts。  
这部分代码：  
```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long lolo;
const int MaxN=1e6+5;
const lolo Inf=0x3f3f3f3f3f3f3f3f;
int N,C,A[MaxN],V;
const int MidN=1e5+5,MidV=105;
lolo dp[MidN][MidV],sfx[MidN];
lolo calc(int a,int b){return (a<=b)?b-a:C;}
int main(){
    scanf("%d%d",&N,&C);memset(dp,0x3f,sizeof(dp));
    for(int i = 1;i <= N;i++){scanf("%d",&A[i]);V=max(V,A[i]);}sfx[V+1]=Inf;
    for(int i = V;i >= 0;i--)dp[1][i]=calc(A[1],i),sfx[i]=min(sfx[i+1],dp[1][i]);
    for(int i = 2;i <= N;i++){
        for(int j = 0;j <= V;j++)dp[i][j]=sfx[j]+calc(A[i],j);
        for(int j = V;j >= 0;j--)sfx[j]=min(sfx[j+1],dp[i][j]);
    }
    lolo ans=Inf;
    for(int i = 0;i <= V;i++)ans=min(ans,dp[N][i]);
    printf("%lld",ans);
    return 0;
}
```
考虑正解，不难发现 `calc` 的转移暗藏着不少共性：要么加个常量，要么加个等差数列；[这个巨佬的博客](https://www.cnblogs.com/yanshanjiahong/articles/17825160.html)启示我们——
> 若某一维（通常是后一维）的转移具有较强的共性时，可以考虑利用整体 dp 优化。

分析到这一步，肯定不能不考虑线段树了。线段树优化线性 dp 的常用套路实际上是把原 dp 的第一维滚掉（因为转移都只与 $dp_{i-1}$ 的值有关，然后把余下的一维数组摊到线段树上维护。（想了解同类题目？见文末）  
考虑一下我们在线段树上要干些什么。推一下可以发现：我们每一轮更新首先是在 $sfx$ 数组上，以 $A_i$ 为界，$[0,A_i)$ 上面我们区间加一个常量 $C$（对应原题中“老师会不高兴”这部分），$[A_i,N]$ 部分我们加一个首项为 0，公差为 1 的等差数列。这个时候其实我们得到的就是整个 $dp_i$ 数组；然后我们对它做一遍后缀和，以得到下次转移的基础。不妨画个图直观理解：  
![](https://cdn.luogu.com.cn/upload/image_hosting/4xea31vf.png)  
最后答案就是最后一轮更新完时的全局最小值。  
线段树上，支持区间加，维护区间最小值都是平凡的；其它操作似乎都没有那么平凡；不过，我们要有一双善于发现单调性的眼睛！观察到 $sfx$ 永远单调不递减，$dp$ 以 $A_i$ 为界前后两段也永远单调不递减。  
单调性既保证了支持等差数列加操作时也可以很正确地维护区间最小值（因为这题里面等差数列也是个单调不递减的东西，单调不递减+单调不递减=单调不递减，区间最小值一定在最左端）也保证了我们可以通过线段树上二分的方式找到左区间第一个大于等于 $dp_{i,A_i}$ 值的位置（记为 $pos$），然后把 $[pos,A_i)$ 推平。  
好了这题讲完了，接下来就是代码实现了！记得离散化！  
什么你不会区间加等差数列？左转[这↑里↓](https://www.luogu.com.cn/article/foe1i8ns)。  
对于本人这种蒟蒻来说，这种线段树操作多而杂的题目并不好写（然而在某些神犇的眼中可能只有 CF\*2300）。注意点还是不少的。仔细想想推平 tag 怎么下传，以及线段树二分怎么写。  
最后，完整代码奉上！马蜂良好适合阅读（虽然没有注释就是了QAQ）  
```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long lolo;
const int MaxN=1e6+5;
const lolo Inf=0x3f3f3f3f3f3f3f3f;
int N,C,A[MaxN],B[MaxN],M;
int qrdint(){
    int k=0,f=1;char ch=getchar();
    while(ch<'0'||ch>'9'){if(ch=='-')f=-1;ch=getchar();}
    while('0'<=ch&&ch<='9')k=k*10+(ch-'0'),ch=getchar();
    return k*f;
}
struct SegTree{
    lolo mn[MaxN<<2],atag[MaxN<<2],dtag[MaxN<<2],ftag[MaxN<<2];
    int ls(int p){return p<<1;}
    int rs(int p){return (p<<1)|1;}
    void init(){
        memset(mn,0,sizeof(mn)),memset(atag,0,sizeof(atag));
        memset(ftag,-1,sizeof(ftag)),memset(dtag,0,sizeof(dtag));
    }
    void pushup(int p){mn[p]=min(mn[ls(p)],mn[rs(p)]);}
    void makeatag(int p,lolo val){mn[p]+=val,atag[p]+=val;}
    void makeftag(int p,lolo val){mn[p]=val,ftag[p]=val,atag[p]=dtag[p]=0;}
    void makedtag(int p,int l,lolo val){mn[p]+=B[l]*val,dtag[p]+=val;}
    void pushdown(int p,int l,int mid){
        if(ftag[p]!=-1){makeftag(ls(p),ftag[p]),makeftag(rs(p),ftag[p]);ftag[p]=-1;}
        if(atag[p]){makeatag(ls(p),atag[p]),makeatag(rs(p),atag[p]);atag[p]=0;}
        if(dtag[p]){makedtag(ls(p),l,dtag[p]),makedtag(rs(p),mid+1,dtag[p]);dtag[p]=0;}
    }
    void addupd(int p,int l,int r,int x,int y,lolo val){
        if(x<=l&&r<=y){makeatag(p,val);return;}
        int mid=(l+r)>>1;pushdown(p,l,mid);
        if(x<=mid)addupd(ls(p),l,mid,x,y,val);
        if(y>mid)addupd(rs(p),mid+1,r,x,y,val);
        pushup(p);
    }
    void flaupd(int p,int l,int r,int x,int y,lolo val){
        if(x<=l&&r<=y){makeftag(p,val);return;}
        int mid=(l+r)>>1;pushdown(p,l,mid);
        if(x<=mid)flaupd(ls(p),l,mid,x,y,val);
        if(y>mid)flaupd(rs(p),mid+1,r,x,y,val);
        pushup(p);
    }
    void ariupd(int p,int l,int r,int x,int y,lolo mns,lolo cmd){
        if(x<=l&&r<=y){makeatag(p,mns),makedtag(p,l,cmd);return;}
        int mid=(l+r)>>1;pushdown(p,l,mid);
        if(x<=mid)ariupd(ls(p),l,mid,x,y,mns,cmd);
        if(y>mid)ariupd(rs(p),mid+1,r,x,y,mns,cmd);
        pushup(p);
    }
    lolo getmin(int p,int l,int r,int x,int y){
        if(x<=l&&r<=y)return mn[p];
        int mid=(l+r)>>1;lolo res=Inf;pushdown(p,l,mid);
        if(x<=mid)res=min(res,getmin(ls(p),l,mid,x,y));
        if(y>mid)res=min(res,getmin(rs(p),mid+1,r,x,y));
        pushup(p);return res;
    }
    int binaser(int p,int l,int r,int x,int y,lolo val){
        if(l==r)return mn[p]>=val?l:-1;
        int mid=(l+r)>>1,res=-1;pushdown(p,l,mid);
        if(x<=l&&r<=y){
            if(mn[ls(p)]>val)return l;
            if(mn[ls(p)]<=val&&mn[rs(p)]>val){
                res=binaser(ls(p),l,mid,x,y,val);
                return res==-1?mid+1:res;
            }
            if(mn[rs(p)]<=val)return binaser(rs(p),mid+1,r,x,y,val);
            return -1;
        }
        if(x<=mid)res=binaser(ls(p),l,mid,x,y,val);
        if(res==-1&&y>mid)res=binaser(rs(p),mid+1,r,x,y,val);
        return res;
    }
}SegTr;
int main(){
    N=qrdint(),C=qrdint();SegTr.init();
    for(int i = 1;i <= N;i++){A[i]=qrdint();B[i]=A[i];}
    sort(B+1,B+N+1);M=unique(B+1,B+N+1)-B-1;
    for(int i = 1;i <= N;i++)A[i]=lower_bound(B+1,B+M+1,A[i])-B;
    for(int i = 1;i <= N;i++){
        SegTr.ariupd(1,1,M,A[i],M,-B[A[i]],1);
        if(A[i]==1)continue;
        SegTr.addupd(1,1,M,1,A[i]-1,C);
        lolo riv=SegTr.getmin(1,1,M,A[i],A[i]);
        int pos=SegTr.binaser(1,1,M,1,A[i]-1,riv);
        if(pos!=-1)SegTr.flaupd(1,1,M,pos,A[i]-1,riv);
    }
    printf("%lld",SegTr.getmin(1,1,M,1,M));
    return 0;
}
```
最后是一份[线段树优化dp题单](https://www.luogu.com.cn/training/606601)送给看到这的各位
