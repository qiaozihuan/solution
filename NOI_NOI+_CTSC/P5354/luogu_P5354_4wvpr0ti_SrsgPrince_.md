# Luogu P5354 [Ynoi2017] 由乃的 OJ Solution

这题有弱化版：[P2114 [NOI2014] 起床困难综合症](https://www.luogu.com.cn/problem/P2114)。

题面传送门：[P5354 [Ynoi2017] 由乃的 OJ](https://www.luogu.com.cn/problem/P5354)。

推荐在我的 [博客](https://www.luogu.com.cn/blog/fy123333/LuoguP5354Solution) 中查看。

## 题目分析 Hint

题目：给一棵有 $n$ 个点的树，每一个点包裹一个位运算 $opt$ 和一个权值 $x$，位运算有 `&`，`|`，`^` 三种，分别用 $1,2,3$ 表示。

每次询问包含三个整数 $x,y,z$，初始选定一个数 $v$。然后 $v$ 依次经过从 $x$ 到 $y$ 的所有节点，每经过一个点 $i$，v 就变成了 $v opt_i x_i$，所以她想问你，最后到 $y$ 时，希望得到的值尽可能大，并求最大值。给定的初始值 $v$ 必须在 $[0,z]$ 之间。

对于修改操作，每次三个整数 $x,y,z$，表示把 $x$ 点的操作改为 $y$，数值改为 $z$。

数据范围：$0 \leq n,m \leq 1 \times 10^5$，操作的值小于 $2^{64}$。

这道题是上述题目的带修，如果没有这个带修，那么就是跑出来所有都是 $0$ 和 $1$ 的答案，然后高位到地位贪心解决，那现在解决树上带修，因为这个询问操作是从 $x$ 到 $y$ 的一条链上的，所以我们可以用轻松维护链信息的数据结构来修改，那就可以用线段树+树剖，或者是 LCT。那么我们首先会想到把这条 $x-y$ 拆位出来，然后按照弱化版的想法，贪心解决。但是这里合并的复杂度 $O(k)$ 的，如果是树剖总复杂度 $O(kn\log^2n)$，LCT $O(kn\log n)$，带上常数很难过。

所以我们要降低合并信息的复杂度，那么我们可以考虑维护中序遍历初始为 $0$ 和反中序遍历初始为 $1$ 的值，我们要让值尽可能的大，那么让总结果的每一位尽可能是 $1$，那么需要两种情况：第一种是一个区间初始为 $0$ 的值的第 $k$ 为 $0$，并且另一个区间初始为 $0$ 的值为 $1$；第二种是第一个区间初始为 $0$ 的第 $k$ 为的值是 $1$，并且另一个区间初始位 $1$ 的值为 $1$。那么有如下式子。

```cpp
// merge
TreeNode ret;
ret.res1=(~lft.res1&rgt.res1)|(lft.res1&rgt.res2);
ret.res2=(~lft.res2&rgt.res1)|(lft.res2&rgt.res2);
```

这里的 $res1$ 指的是初始为 $0$，$res2$ 是指初始为 $1$。那么就把合并信息复杂度降到了 $O(1)$。注意这道题 $k$ 在 $64$，需要开 unsigned long long。

下面给出代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
const unsigned long long maxn=1e6+10;
unsigned long long n,m,k,mn,mx;
unsigned long long fa[maxn],chd[2][maxn],stk[maxn],top,rev[maxn];
struct TreeNode{
    unsigned long long res1,res2;
}val[maxn],head[maxn],tail[maxn];
// 省略上文提到的 merge 操作
inline bool nRoot(register unsigned long long x){
    return chd[0][fa[x]]==x||chd[1][fa[x]]==x;
}
inline void pushUp(register unsigned long long x){
    head[x]=tail[x]=val[x];
    if(chd[0][x]){
        head[x]=merge(head[chd[0][x]],head[x]);
        tail[x]=merge(tail[x],tail[chd[0][x]]);
    }
    if(chd[1][x]){
        head[x]=merge(head[x],head[chd[1][x]]);
        tail[x]=merge(tail[chd[1][x]],tail[x]);
    }
}
inline void reverse(register unsigned long long x){
    swap(head[x],tail[x]);
    swap(chd[0][x],chd[1][x]);
    rev[x]^=1;
}
inline void pushDown(register unsigned long long x){
    if(rev[x]){
        if(chd[0][x])
            reverse(chd[0][x]);
        if(chd[1][x])
            reverse(chd[1][x]);
        rev[x]=0;
    }
}
inline void rotate(register unsigned long long x){
    register unsigned long long y=fa[x],z=fa[y],k=(chd[1][y]==x),w=chd[!k][x];
    if(nRoot(y))
        chd[chd[1][z]==y][z]=x;
    chd[!k][x]=y;
    chd[k][y]=w;
    if(w)
        fa[w]=y;
    fa[y]=x;
    fa[x]=z;
    pushUp(y);
    pushUp(x);
}
inline void pushTag(register unsigned long long x){
    register unsigned long long y=x;
    top=0;
    stk[++top]=y;
    while(nRoot(y))
        stk[++top]=y=fa[y];
    while(top)
        pushDown(stk[top--]);
}
inline void splay(register unsigned long long x){
    pushTag(x);
    while(nRoot(x)){
        register unsigned long long y=fa[x];
        if(nRoot(y))
            rotate((chd[0][y]==x^chd[0][fa[y]]==y)?x:y);
        rotate(x);
    }
    pushUp(x);
}
inline void access(register unsigned long long x){
    for(register unsigned long long y=0;x;x=fa[y=x]){
        splay(x);
        chd[1][x]=y;
        pushUp(x);
    }
}
inline void makeRoot(register unsigned long long x){
    access(x);
    splay(x);
    reverse(x);
}
inline void split(register unsigned long long x,register unsigned long long y){
    makeRoot(x);
    access(y);
    splay(y);
}
inline void link(register unsigned long long x,register unsigned long long y){
    makeRoot(x);
    fa[x]=y;
}
signed main(){
    mn=0;
    mx=~mn;
    quickRead<unsigned long long,unsigned long long,unsigned long long>(n,m,k);
    for(register unsigned long long i=1,u,v;i<=n;++i){
        quickRead<unsigned long long,unsigned long long>(u,v);
        if(u==1)
            val[i]=(TreeNode){mn,v};
        if(u==2)
            val[i]=(TreeNode){v,mx};
        if(u==3)
            val[i]=(TreeNode){v,~v};
    }
    for(register unsigned long long i=1,u,v;i<n;++i){
        quickRead<unsigned long long,unsigned long long>(u,v);
        link(u,v);
    }
    for(register unsigned long long i=1,opt,lft,rgt,w;i<=m;++i){
        quickRead<unsigned long long,unsigned long long,unsigned long long,unsigned long long>(opt,lft,rgt,w);
        if(opt==1){
            split(lft,rgt);
            register TreeNode tmp=head[rgt];
            register unsigned long long res=0;
            for(register long long j=0x3f;j>=0;--j){
                if(tmp.res1&(1ull<<j))
                    res+=(1ull<<j);
                else if(tmp.res2&(1ull<<j)&&w>=(1ull<<j)){
                    res+=(1ull<<j);
                    w-=(1ull<<j);
                }
            }
            quickWrite(res,'\n');
        }
        if(opt==2){
            if(rgt==1)
                val[lft]=(TreeNode){mn,w};
            if(rgt==2)
                val[lft]=(TreeNode){w,mx};
            if(rgt==3)
                val[lft]=(TreeNode){w,~w};
            splay(lft);
        }
    }
    return 0;
}
```
