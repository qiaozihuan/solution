提供一种可能需要卡常的 $O(q\log^2n)$ 做法  
[原题链接](https://www.luogu.com.cn/problem/P7577)  
前置知识：
::::info[主席树求区间内不同元素数量]
相信你能做到这道题肯定是会主席树的，所以我就只讲解实现求不同元素数量的方式。   
我们记录 $nxt_i$ 表示 $i$ 之后的、等于 $a[i]$ 的下一个元素的下标，如果没有则为 $n+1$。
举个例子
|       |1  |2  |3  |4  |5  |6  |
|:-----:|:-:|:-:|:-:|:-:|:-:|:-:|
|$a_i$  |1  |3  |3  |1  |4  |5  |
|$nxt_i$|4  |3  |7  |7  |7  |7  |

现在如果我们要查询区间 $[l,r]$ 内的不同元素数量，我们只需要用主席树维护每个前缀的所有 $nxt$。  
接着只需要查询区间 $[l,r]$ 内有多少个 $nxt$ 满足 $nxt_i > r$。  
比如说区间 $[1,5]$ 内 $nxt > 5$ 的有三个，所以区间内有三个不同的元素。  

为什么这样是对的呢？   
我们设想如果区间内只有一个数 $a_k=x$，那么 $nxt_k$ 肯定不在区间内，则该数只会对答案产生 $1$ 的贡献。  
如果区间内有两个数，则前一个数的 $nxt$ 指向这一个数的位置，显然在区间内，不会产生任何贡献，而后一个数又和上面一样只会产生  $1$ 的贡献。

所以当区间内有多个同样的数时，只会统计最后一个，于是就可以求出不同元素的数量了。
::::

## 题意
$F(l,r)$ 表示 $[l,r]$ 中不同元素的数量，给定一堆 $a,b,c,d,e,f$，记 $A(L,x,y)$ 表示 $F(L,x),F(L,x+1),\cdots,F(L,y)$ 中不同元素的数量，求出区间 $[a,b]$ 中满足
$$e \le A(L,c,d) \le f$$
的数量。  


## 做法
现在我们知道了如何用主席树求出区间内不同元素的数量，所以我们可以快速求出 $F(l,r)$。现在我们思考如何快速求出 $A(L,x,y)$。  
可以发现，从一个区间 $[l,r]$ 转移到区间 $[l,r+1]$ 时，只比前一个区间多了一个数，要么新加入的数在前一个区间内就有，则 $F(l,r+1) = F(l,r)$，要么则比前一个区间多一个元素，$F(l,r+1) = F(l,r)+1$。  
所以现在不妨拿出草稿纸（或者打开记事本），固定一个左端点，右端点在向右移动时，每次新的区间要么比前一个多一，要么不变，则 $F$ 的值肯定也是 $1,1,2,2,3,\cdots$，所以有两个结论
- 最大的区间的 $F$ 肯定不小于其他所有区间。
- $F$ 的最小值到最大值中每一个值都出现过

所以显然 $A(L,x,y) = F(L,y) - F(L,x)+1$。

同样的，我们观察固定 $x,y$，$L$ 不断右移时，$A(L,x,y)$ 的变化。  

可以发现，因为 $x<y$，所以当区间中删除一个数 $a$ 时会出现如下三种情况：   
1. 区间 $[L+1,x]$ 和 $[L+1,r]$ 中都仍然包含 $a$，即 $F(L+1,y),F(L+1,x)$ 均不变，也就是 $A$ 不变。
2. 区间 $[L+1,x]$ 不再包含 $a$，但区间 $[L+1,y]$ 仍然包含。此时 $F(L+1,y)$ 不变，而 $F(L+1,x)$ 变小，即 $A$ 变大
3. 两个区间均不再包含 $a$，同样的 $A$ 也不变

可以发现，在 $x,y$ 固定， $L$ 向右移时，$A(L,x,y)$ 也是单调不降的。又因为我们要求出的 $A$ 必须在某个区间内，所以我们可以直接二分求出区间左右端点的极限情况，再用刚刚求出 $A(L,x,y)$ 的同样的方式计算合法的 $L$ 的数量。

## 时间复杂度
主席树每次查询为 $O(\log n)$，二分上界为 $n$，所以时间复杂度为 $O(\log n)$。综上总时间复杂度为 $O(q\log^2n)$。 

**注意**：如果你的代码写的和我一样史，常数大的话可能需要卡常。

::::success[Code]
```cpp line-numbers
#include<bits/stdc++.h>
using namespace std;

#define lp(p) (tree[p].ls)
#define rp(p) (tree[p].rs)
#define F(l,r)  (query(root[(l)-1],root[(r)],(r)+1,n+1))
const int N = 3e5+5;
int n,g[N];

struct nd{
    int l,r,ls,rs,cnt,sum;
}tree[22*N];
int cnt;
int root[N];

inline void build(int &p,int l,int r)
{
    p = ++cnt;
    tree[p] = {l,r};
    if(l == r)  return ;
    int mid = l+r>>1;
    build(lp(p),l,mid);
    build(rp(p),mid+1,r);
}

 inline void insert(int &x,int y,int l,int r,int d)
{
    x = ++cnt;
    tree[x] = tree[y];
    if(l == r) 
    {
        tree[x].cnt++;
        return ;
    }
    int mid = l+r>>1;
    if(mid < d)    insert(rp(x),rp(y),mid+1,r,d);
    else            insert(lp(x),lp(y),l,mid,d);

    tree[x].cnt = tree[lp(x)].cnt + tree[rp(x)].cnt;
}

//查询F([l,r])
inline int query(int x,int y,int l,int r)
{
    if(l <= tree[x].l && tree[x].r <= r)
    {
        return tree[y].cnt - tree[x].cnt;
    }
    int mid = tree[x].l + tree[x].r>>1;
    int res = 0;
    if(mid >= l)res += query(lp(x),lp(y),l,r);
    if(mid < r) res += query(rp(x),rp(y),l,r);
    return res; 
}
int lsh[N];
int ccnt;
int nxt[N];
int mi[N];

int vv[5];

inline int read() {
    int x = 0, f = 1;
    char ch = getchar();
    while (ch < '0' || ch > '9') {
        if (ch == '-') f = -1;
        ch = getchar();
    }
    while (ch >= '0' && ch <= '9') {
        x = x * 10 + ch - '0';
        ch = getchar();
    }
    return x * f;
}


int main()
{
    ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
    int q;
    n=read();q=read();
    int mx=0;
    for(int i=1;i<=n;i++)  
    {
        g[i] = read();
        mx = max(mx,g[i]);
        lsh[++ccnt] = g[i];
    }
    sort(lsh+1,lsh+ccnt+1);
    ccnt = unique(lsh+1,lsh+ccnt+1) - lsh-1;
    for(int i=1;i<=n;i++)
    {
        g[i] = lower_bound(lsh+1,lsh+ccnt+1,g[i])-lsh;
    }
    
    for(int i=n;i>=1;i--)
    {
        if(mi[g[i]] == 0)   mi[g[i]] = n+1;
        nxt[i] = mi[g[i]];
        mi[g[i]] = i;
    }
    build(root[0],1,n+1);
    for(int i=1;i<=n;i++)
    {
        insert(root[i],root[i-1],1,n+1,nxt[i]);
    }

    int lstans=0;
    for(int i=1;i<=q;i++)
    {
        int a,b,c,d,e,f;
        vv[0]=read();vv[1]=read();
        vv[2]=read();vv[3]=read();
        e=read();f=read();
        for(int i=0;i<=3;i++)vv[i] = ((vv[i]+lstans)%n)+1;
        sort(vv+0,vv+4);
        a=vv[0];b=vv[1];c=vv[2];d=vv[3];
        
        int l=a,r=b+1;
        while(l < r)
        {
            int mid =l+r>>1;
            int G = F(mid,d) - F(mid,c) + 1;
            if(e <= G)  r=mid;
            else    l=mid+1;
        }
        int en=l;
        l=a,r=b+1;
        while(l<r)
        {
            int mid =l+r>>1;
            int G = F(mid,d) - F(mid,c) + 1;
            if(G <= f)  l=mid+1;
            else    r=mid;
        }
        int us = l-1;
        int ans = max(0, us - en + 1);
        cout<<ans<<"\n";
        lstans = ans;
    }

    return 0;
}
```
::::
