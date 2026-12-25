*前言：这道题是本蒟蒻深度思考 4h+ 和写代码调试共 4h+ 后切掉的，记录了许多思考中的细节，希望能对后来者有帮助~*

## [题目大意](https://www.luogu.com.cn/problem/P11219)

给定一个长为 $n$ 的非负整数序列 $a$ 和 $c_{1},c_{2},w_{1},w_{2}$，youyou 和 yy 在上面做游戏。

youyou 先开始，初始时序列整体为蓝，每回合流程如下：

- youyou 选定 $l,r$，满足 $r-l+1 \le c_{1}$ 且 $\sum_{i=l}^{r} a_i \le w_{1}$，将区间 $[l,r]$ 标红。
- yy 选定 $l,r$，满足 $r-l+1 \le c_{2}$ 且 $\sum_{i=l}^{r} a_{i} > w_{2}$，将区间 $[l,r]$ 标蓝。

youyou 的获胜目标是在 $10^{51971}$ 回合内的任意时刻将整个序列标红，yy 则是让他无法达成胜利条件。（换句话来说就是永远无法让 youyou 达成嘛）

有 $q$ 次操作 `opt x y`，分为两种，$opt = 1$ 时表示将位置 $x$ 加 $y$，$opt = 2$ 时则表示询问当他们在区间 $[x,y]$ 上做游戏时谁会赢。youyou 赢则输出 `cont`，yy 赢输出 `tetris`。

- 保证操作 $1$ 时 $0 \le y \le 10^{9}$，操作 $2$ 时区间合法；
- $1 \le n,q,c_{1},c_{2} \le 3 \times 10^{5},0 \le a_{i},w_{1},w_{2} \le 10^{9}$；
- 至少有一次询问。

## 开始解题
拿到这种判定任意区间以及各种任意选择组合等的题时，我们要考虑当给定一个区间/组合时该怎么做，然后再进行推广，这样就不会觉得无从下手。本题则是对已知区间进行分析。

让我们进一步细分，先考虑单回合操作。以下均以性质 $x$ 进行对性质的表述。

> 1. 易得：无论是谁，如果选择了某个区间进行操作，那么这个区间一定是无法再向左右直接扩展的（即**极长**的），这样做一定不劣。既然可以操作，那为什么不呢。

回来一层，考虑给定区间（以下称作“序列”）的情况下双方的胜利条件是什么。

> 2. 当序列最大值大于 $w_{1}$ 时，yy 必胜；
> 3. 当序列长度小于等于 $c_{1}$ 且元素之和小于等于 $w_{1}$ 时，youyou 必胜。

性质 $2,3$ 是很显然的：序列最大值导致了 youyou 根本无法操作至少一个元素，youyou 是先手，如果他能一步到位，yy 连一点机会都没有。

思考其它情况。此时我们都有一个朦胧的判断：

> yy 胜利时，如果不是性质 $2$ 的情况，则他必有一个位置在不断和 youyou 左右互搏。

只是将其抽象出来比较困难，那该如何建立起直观清晰的描述呢？我的方法就是：先看特殊点。

> 4. youyou 胜利时，他必有某步将两个边界染红（不一定同时）。如果 youyou 无法同时染红两个边界，yy 却可以将它们染蓝（也不一定同时），那么如果 youyou 在某步染红了第一个边界，yy 就可以立即将其蓝回去。此时，两个边界就必会一直保持蓝色，youyou 无法获胜。

发现这种情况可拓展，只要存在两个点满足该条件即可，因为 youyou 的获胜条件是需要让**所有点**都变红的！因此，我们有：

> 5. 如果存在一个点对 $(i,j)$，使得区间 $[i,j]$ 不满足 youyou 的操作条件（即无法一步染红），但 $i,j$ 均可以被 yy 操作，那么 yy 必胜。称这种点对为“必败点对”，那么 youyou 获胜的必要条件就是序列中不能出现任何一对“必败点对”。

当真的存在 $(i,j)$ 是必败点对时，会出现什么情况？

发现 $i,j$ 此时一定无法被 youyou 同时操作，那么更大的包含 $[i,j]$ 的区间也一定无法被 youyou 同时操作，这是由于元素的非负性，更大区间的元素和一定不小于 $[i,j]$ 的，且长度也比 $[i,j]$ 更长。即：

> 6. 如果存在 $a < i < j < b$，$(i,j)$ 是必败点对且 $a,b$ 均可被 yy 操作，$(a,j),(i,b),(a,b)$ 也**一定均为必败点对**。

设序列内第一个能被 yy 操作的点为 $p$，最后一个则为 $q$，那么只要存在任何一对 $(i,j)$ 是必败点对，据性质 $6$，$(p,q)$ 也一定是必败点对。**所以，我们只需要看 $[p,q]$ 是否能够被 youyou 一步之内操作完成即可。**

如何找到 $(p,q)$ 呢？既然是开头/末尾的元素，那么先看一个关于它的显然的性质，此时我们定义“危险区间”为 yy 能够操作的**所有点集之并**形成的区间：

> 7. 如果 $i$ 能够被 yy 操作且 $i$ 不是其所在的危险区间的开头，那么一定存在一点 $j < i$，使得 $j$ 能够被 yy 操作。$i$ 不是结尾的情况同理，即一定存在 $i < j$ 使得 $j$ 能够被 yy 操作。

根据性质 $1$，如果 yy 能够操作，那么他一定选得尽量长，即形如 $[i,\min(y,i+c_{2}-1)]$ 的区间。既然我们要找的是第一个/最后一个 yy 能够操作的点，那么据性质 $7$，有如下结论：

> 8. $p$ 一定是第一个满足区间 $[p,\min(y,p+c_{2}-1)]$ 是危险区间的点，$q$ 对称同理，为满足 $[\max(x,q-c_{2}+1),q]$ 的最后一个点。
> 9. 如果 $[i,j]$ 不是 yy 能够一步操作的区间且其区间长度大于 $1$，小于等于 $c_{2}$，那么 $[i+1,j],[i,j-1]$ 也不能。

性质 $9$ 是因为如果某区间长度符合要求但是无法操作，那么其区间和一定小于等于 $w_{2}$，并且更短小的区间意味着不会更大的区间和。

考虑 $p,q$ 的性质。一个区间是危险区间，当且仅当它内部所有点均可被 yy 操作。那么现在记 $f_{i}$ 为 $[i,i+c_{2}-1]$ 内的区间和，$g_{i}$ 为 $[i-c_{2}+1,i]$ 内的区间和，如果超出 $[1,n]$ 的范围就设为 $- \inf$。

那么，在 $[x,y]$ 寻找 $p,q$ 的过程等价于：

1. 寻找在 $[x,y-c_{2}+1]$ 中第一个满足 $f_{i} > w_{2}$ 的 $i$；
2. 寻找在 $[x+c_{2}-1,y]$ 中最后一个满足 $g_{j} > w_{2}$ 的 $j$；
3. 如果序列长度小于 $c_{2}$，则只需判断一下 $[x,y]$ 整个序列即可。

判定 $1$ 的依据是，如果 $y-c_{2}+1$ 不是满足判定 $1$ 的点（这意味着区间 $[y-c_{2}+1,y]$ 不能被 yy 操作），那么根据性质 $9$，$[y-c_{2}+2,y]$ 之内的任意点也必然不能被 yy 操作。判定 $2$ 同理。

如果找不到，则说明序列内没有 yy 能够操作的点，youyou 必胜。

这样的话，给定区间时，关于谁嬴谁输的判断就做完了。

现在再回来一层，考虑对于整个原序列的任意区间该怎么做。发现此时的全局 $\max$ 等均转变为了区间的查询，修改似乎也很好做。

那么梳理一下，发现我们需要维护的是原序列区间 $\max$、区间和、$f,g$ 的区间 $\max$；操作 $2$ 在 $f,g$ 中相当于做区间加（因为一个位置的变化牵扯到一个区间内所有计入它的位置的变化）。

线段树正是不二选择！关于 $p,q$ 的查找，依据判定 $1,2$，线段树上二分即可。时间复杂度 $O((n+q)\log n)$，空间复杂度 $O(n)$。

## 进行实现
```cpp
#include<stdio.h>
int n,q,c1,c2,w1,w2;
int a[300005];
int opt,x,y;
const long long Inf=4000000000000000000;
long long s1[300005],s2[300005];//s1 对应了 f，s2 对应了 g
long long mx(long long a,long long b){
    return a>b?a:b;
}
long long mn(long long a,long long b){
    return a<b?a:b;
}
struct STree{//维护原序列
    struct Point{
        long long mxn,sum;
    }p[1200005];
    void pushup(int x){
        p[x].mxn=mx(p[x<<1].mxn,p[x<<1|1].mxn);
        p[x].sum=p[x<<1].sum+p[x<<1|1].sum;
        if(p[x].sum>mx(w1,w2)){//如果已经足够大，则直接设置为 Inf 即可
            p[x].sum=Inf;
        }
        return;
    }
    void build(int x,int workl,int workr){
        if(workl==workr){
            p[x].mxn=p[x].sum=a[workl];
            return;
        }
        int mid=(workl+workr)>>1;
        build(x<<1,workl,mid),build(x<<1|1,mid+1,workr);
        pushup(x);
        return;
    }
    void update(int x,int workl,int workr,int b,int k){
        if(workl==workr){
            p[x].sum+=k,p[x].mxn+=k;
            if(p[x].sum>mx(w1,w2)){
                p[x].sum=Inf;
            }
            return;
        }
        int mid=(workl+workr)>>1;
        if(b<=mid){
            update(x<<1,workl,mid,b,k);
        }else{
            update(x<<1|1,mid+1,workr,b,k);
        }
        pushup(x);
        return;
    }
    long long querymx(int x,int workl,int workr,int bl,int br){
        if(workl>br||workr<bl){
            return -Inf;
        }
        if(workl>=bl&&workr<=br){
            return p[x].mxn;
        }
        int mid=(workl+workr)>>1;
        return mx(querymx(x<<1,workl,mid,bl,br),querymx(x<<1|1,mid+1,workr,bl,br));
    }
    long long querysm(int x,int workl,int workr,int bl,int br){
        if(workl>br||workr<bl){
            return 0;
        }
        if(workl>=bl&&workr<=br){
            return p[x].sum;
        }
        int mid=(workl+workr)>>1;
        return mn(Inf,querysm(x<<1,workl,mid,bl,br)+querysm(x<<1|1,mid+1,workr,bl,br));//此处同理
    }
}stree;
struct STree1{//维护 f,g，stree1 维护 f，stree2 维护 g
    struct Point{
        long long lazy,mxn;
    }p[1200005];
    void pushup(int x){
        p[x].mxn=mx(p[x<<1].mxn,p[x<<1|1].mxn);
        return;
    }
    void pushdown(int x){
        if(!p[x].lazy){
            return;
        }
        p[x<<1].lazy+=p[x].lazy,p[x<<1|1].lazy+=p[x].lazy;
        p[x<<1].mxn+=p[x].lazy,p[x<<1|1].mxn+=p[x].lazy;
        p[x].lazy=0;
        return;
    }
    void build(int x,int workl,int workr,bool type){//type=0 则维护 f，=1 则维护 g
        if(workl==workr){
            p[x].mxn=(type?s2[workl]:s1[workl]);
            return;
        }
        int mid=(workl+workr)>>1;
        build(x<<1,workl,mid,type),build(x<<1|1,mid+1,workr,type);
        pushup(x);
        return;
    }
    void update(int x,int workl,int workr,int bl,int br,int k){
        if(workl>br||workr<bl){
            return;
        }
        if(workl>=bl&&workr<=br){
            p[x].lazy+=k,p[x].mxn+=k;
            return;
        }
        pushdown(x);
        int mid=(workl+workr)>>1;
        update(x<<1,workl,mid,bl,br,k),update(x<<1|1,mid+1,workr,bl,br,k);
        pushup(x);
        return;
    }
    int query(int x,int workl,int workr,int bl,int br,bool type){//线段树上二分，type=0 则查找满足 f 的第一个，=1 则查找满足 g 的最后一个
        if(p[x].mxn<=w2){//此区间内不存在
            return -1;
        }
        if(workl==workr){//找到了
            return workl;
        }
        pushdown(x);//记得先下推标记
        int mid=(workl+workr)>>1;
        if(br<=mid){
            return query(x<<1,workl,mid,bl,br,type);
        }
        if(bl>mid){
            return query(x<<1|1,mid+1,workr,bl,br,type);
        }
        if(type){
            int res=query(x<<1|1,mid+1,workr,bl,br,type);
            if(~res){//找到就优先返回对应一边的
                return res;
            }
            return query(x<<1,workl,mid,bl,br,type);
        }
        int res=query(x<<1,workl,mid,bl,br,type);
        if(~res){
            return res;
        }
        return query(x<<1|1,mid+1,workr,bl,br,type);
    }
}stree1,stree2;
bool L(int p,int q){//判断区间 [p,q] 内能否被一次染红
    return q-p+1<=c1&&stree.querysm(1,1,n,p,q)<=w1;
}
bool win(){
    if(stree.querymx(1,1,n,x,y)>w1){//youyou 无法操作至少一个点
        return 0;
    }
    if(L(x,y)){//youyou 能一步到位
        return 1;
    }
    if(y-x+1<=c2){//情况 1
        if(stree.querysm(1,1,n,x,y)<=w2){
            return 1;//yy 无法操作
        }
        return 0;//yy 能够操作整个序列。此时由于上一个判别，youyou 是无法顾及所有的点的，因此必然存在必败点对
    }
    int p=stree1.query(1,1,n,x,y-c2+1,0);//查找 1
    if(p==-1){
        return 1;
    }
    int q=stree2.query(1,1,n,x+c2-1,y,1);// 查找 2
    if(q==-1){
        return 1;
    }
    return L(p,q);//找到了，进行判断
}
int main(){
    scanf("%d%d%d%d%d%d",&n,&q,&c1,&c2,&w1,&w2);
    for(int i=1;i<=n;i++){
        scanf("%d",&a[i]);
    }
    stree.build(1,1,n);
    for(int i=1;i<=n;i++){//预处理，由于 stree 必须动态维护区间和，就干脆直接拿来用，不做前缀和了
        if(i+c2-1<=n){
            s1[i]=stree.querysm(1,1,n,i,i+c2-1);
        }else{
            s1[i]=-Inf;
        }
        if(i-c2+1>=1){
            s2[i]=stree.querysm(1,1,n,i-c2+1,i);
        }else{
            s2[i]=-Inf;
        }
    }
    stree1.build(1,1,n,0),stree2.build(1,1,n,1);//建树
    while(q--){
        scanf("%d%d%d",&opt,&x,&y);
        switch(opt){
            case 1:{
                stree.update(1,1,n,x,y);
                stree1.update(1,1,n,mx(1,x-c2+1),x,y);//注意边界
                stree2.update(1,1,n,x,mn(n,x+c2-1),y);
                break;
            }
            case 2:{
                if(win()){
                    printf("cont\n");
                }else{
                    printf("tetris\n");
                }
                break;
            }
        }
    }
    return 0;
}
```
