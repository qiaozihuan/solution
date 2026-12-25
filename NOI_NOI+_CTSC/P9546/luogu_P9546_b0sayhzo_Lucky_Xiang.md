## 题目

[P9546](https://www.luogu.com.cn/problem/P9546)

## 分析

如果区间中没有 $0$，则整个区间表示一个环，否则表示若干条链。

这启示我们按照图的形状分类讨论。

### 链

不妨考虑最简单的情况，即棋子初始在链的一个端点上。假如在某一步中，A 并没有把某一条边取完，则 B 可以直接回头把这条边取完，A 就输了。所以两人走的每一步都必须把边取完，走到端点就结束了。在这种情况下，链长（边的个数）为奇数先手就必胜，否则后手必胜。

而对于其他情况，不妨假设链长为 $len$。

- 若 $len$ 为奇数，则对于任意初始位置，棋子两侧的长度必定为一奇一偶，先手只要往奇数方向走（并取尽边权）就能获胜。
  
  在这种情况下，获胜点个数为 $len+1$。

- 若 $len$ 为偶数，不妨对初始位置进行讨论。

  1. 若两侧长度都是奇数，则先手无论往哪个方向走（并取尽边权）都必胜。
  2. 若两侧长度都是偶数，如果先手第一步取尽则后手将面对一条奇链，先手必败；如果先手不取尽，则后手面对的是两侧长度都是奇数的链，先手必败。
  
  在这种情况下，获胜点个数为 $len\over 2$。

### 环

同样的道理，可以对环长进行讨论。不妨设环长为 $len$。

- 若 $len$ 为奇数，则先手只要取尽一条边就能让后手面对偶链，从而必胜。

  在这种情况下，获胜点个数为 $len$。
  
- 若 $len$ 为偶数，则 A 只要取尽一条边则 B 会面对奇链的情况，从而 A 必败。所以两人都不会取尽任意一条边。

  反观原来的规则，是不能将 $0$ 变成 $-1$，而现在的新规则是不能将 $1$ 变成 $0$。所以现在的 $1$ 就相当于原来的 $0$。也就是说，将环上的所有边权同时减 $1$ 是不影响结果的。如此一直转化，就会使环上所有的边同时减去它们的最小值，从而使环断开成若干条链，就可以用上述方法继续处理了。
  
  
## 维护

可以用线段树维护答案的值。具体的，可以维护最长不等于最小值的前后缀的长度，然后在 `push_up` 时计算答案。总复杂度为 $O(q\log m)$。

## 代码

```cpp
#include<bits/stdc++.h>
#define ls(u) (u)<<1
#define rs(u) (u)<<1|1
#define LS(u) t[ls(u)]
#define RS(u) t[rs(u)]
using namespace std;
const int mn=300010;
struct node
{
    int L,R;
    int mi;
    int lenL,lenR;
    bool st;
    int cnt;
};
node merge(node A,node B,int op)
{
    node C;
    C.L=A.L; C.R=B.R;
    C.mi=min(A.mi,B.mi);
    op=min(op,C.mi);
    if(A.mi!=op)A.lenL=A.lenR=A.R-A.L+1, A.cnt=0;
    if(B.mi!=op)B.lenL=B.lenR=B.R-B.L+1, B.cnt=0;
    C.cnt=A.cnt+B.cnt;
    if(C.mi!=op)
    {
        C.lenL=C.lenR=C.R-C.L+1;
        C.st=0;
        C.cnt=0;
    }
    else
    {
        if(A.mi!=op)A.lenL=A.lenR=A.R-A.L+1, A.cnt=0;
        if(B.mi!=op)B.lenL=B.lenR=B.R-B.L+1, B.cnt=0;
        C.lenL=A.lenL; C.lenR=B.lenR;
        if(A.mi!=op)C.lenL+=B.lenL;
        if(B.mi!=op)C.lenR+=A.lenR;
        if(A.mi==op && B.mi==op)
        {
            int len=A.lenR+B.lenL;
            if(len%2==1)C.cnt+=len+1;
            else C.cnt+=len/2;
        }
        C.st=1;
    }
    return C;
}
int n,q;
int a[mn];
struct SMT
{
    node t[mn*4];
    void build(int u,int L,int R)
    {
        t[u]={L,R,0,0,0,0,0};
        if(L==R)
        {
            t[u].mi=a[L];
            return;
        }
        int mid=(L+R)>>1;
        build(ls(u),L,mid); build(rs(u),mid+1,R);
        t[u]=merge(LS(u),RS(u),1e9);
    }
    void change(int u,int p,int x)
    {
        if(t[u].L==t[u].R)
        {
            t[u].mi=x;
            return;
        }
        int mid=(t[u].L+t[u].R)>>1;
        if(p<=mid)change(ls(u),p,x);
        else change(rs(u),p,x);
        t[u]=merge(LS(u),RS(u),1e9);
    }
    int get_min(int u,int l,int r)
    {
        if(l>t[u].R || r<t[u].L)return 1e9;
        if(l<=t[u].L && t[u].R<=r)return t[u].mi;
        return min(get_min(ls(u),l,r),get_min(rs(u),l,r));
    }
    node query(int u,int l,int r,int op)
    {
        if(l<=t[u].L && t[u].R<=r)return t[u];
        int mid=(t[u].L+t[u].R)>>1;
        if(r<=mid)return query(ls(u),l,r,op);
        if(l>=mid+1)return query(rs(u),l,r,op);
        return merge(query(ls(u),l,r,op),query(rs(u),l,r,op),op);
    }
};
SMT M;
int op,x,y,L,R;
int res;
int main()
{
    ios::sync_with_stdio(false);
    cin.tie(0); cout.tie(0);
    cin>>n>>q;
    for(int i=1;i<=n;i++)cin>>a[i];
    M.build(1,1,n);
    while(q--)
    {
        cin>>op;
        if(op==1)
        {
            cin>>x>>y;
            M.change(1,x,y);
        }
        else
        {
            cin>>L>>R;
            if((R-L+1)%2==1)
            {
                x=M.get_min(1,L,R);
                if(x)cout<<R-L+1<<'\n';
                else
                {
                    auto k=M.query(1,L,R,x);
                    res=k.cnt;
                    int len=k.lenL+k.lenR;
                    if(len%2==1)res+=len+1;
                    else res+=len/2;
                    cout<<res<<'\n';
                }
            }
            else
            {
                x=M.get_min(1,L,R);
                auto k=M.query(1,L,R,x);
                res=k.cnt;
                int len=k.lenL+k.lenR;
                if(len%2==1)res+=len+1;
                else res+=len/2;
                cout<<res<<'\n';
            }
        }
    }
    return 0;
}
```
