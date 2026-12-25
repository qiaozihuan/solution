## 题目大意

 - 有 $n$ 个球，初始都为红色，编号为 $0$ 到 $n-1$。
 - 有 $m$ 个传感器，编号为 $1$ 到 $m$，第 $i$ 个传感器监控范围为 $\left[l_i,r_i\right]$，它的激活条件为：$\left[l_i,r_i\right]$ 中恰好有一个红球。
 - 一共有 $n$ 次操作，第 $i$ 次操作会将第 $a_i$ 个球涂成蓝色。
 - 第 $i$ 次操作后，我们需要求出所有被激活的传感器的编号的平方和 $v_i$。特别的，$v_0$ 为初始状态下的所有被激活的传感器的编号的平方和。
 - 输入的 $a_i'$ 是经过加密的，真实的 $a_i=(a_i'+v_{i-1})\bmod n$。输入保证 $a_i$ 互不相同。

---

## 解题思路

众所周知，一个区间在一棵线段树上最多对应 $\log_2 n$ 个节点。由于传感器激活条件为 $\left[l_i,r_i\right]$ 中恰好有一个红球，所以我们只需要关心一个区间的红球的数量和是否为 $1$，也就是这 $\log_2 n$ 个节点的权值和是否为 $1$。
可以想到，只有在一个节点的权值为 $0$ 或 $1$ 时，对应这个节点的区间和才有可能为 $1$，可以考虑在节点权值为 $0$ 或 $1$ 时更新传感器监控范围内的红球的数量和，如果为 $1$，将答案加上这个传感器的编号和，如果为 $0$，将答案减去这个传感器的编号和。
由于每一个区间最多对应 $\log_2 n$ 个节点，所以每一个区间最多被更新 $2\times\log_2 n$ 次，所以时间复杂度为 $O(n\log n)$，可以通过本题。

---

## AC代码

```cpp
#include <cctype>
#include <cstdio>
#include <vector>

using ll=long long;
using std::vector;

template<typename T>
T read();

vector<int> tree;// 一个普通的区间和线段树
vector<vector<int>> cgq;// 用于记录树上的每一个节点对应的传感器
vector<int> cnt;// 记录每一个区间中的红球数量
ll res=0;

#define lc (p<<1)
#define rc (p<<1|1)
#define mid (l+((r-l)>>1))

void build(int p,int l,int r)
{
    tree[p]=r-l+1;
    if(l==r) return;
    build(lc,l,mid);
    build(rc,mid+1,r);
}

//找到每一个传感器所对应的节点
void findcgq(int p,int l,int r,int fl,int fr,int idx)
{
    if(fl<=l&&r<=fr)
    {
        cgq[p].emplace_back(idx);
        return;
    }
    if(fl<=mid) findcgq(lc,l,mid,fl,fr,idx);
    if(mid<fr) findcgq(rc,mid+1,r,fl,fr,idx);
}

void upd(int p,int l,int r,int n)
{
    --tree[p];
    if(l!=r)
    {
        if(n<=mid) upd(lc,l,mid,n);
        else upd(rc,mid+1,r,n);
    }
    if(tree[p]==1)
    {
        for(const int &idx:cgq[p])
        {
            // 由于我们只在区间为 0 或 1 时更新，
            // 所以我们会将 r-l+1 个红球更新为 1 个，
            // 也就是减 r-l。
            cnt[idx]-=r-l;
            if(cnt[idx]==1) res+=(ll)idx*idx;
        }
    }
    else if(!tree[p])
    {
        for(const int &idx:cgq[p])
        {
            // 同理，在这里我们将 1 个红球更新为 0 个，也就是减 1.
            --cnt[idx];
            if(!cnt[idx]) res-=(ll)idx*idx;
            else if(cnt[idx]==1) res+=(ll)idx*idx;
        }
    }
}

int main()
{
    int T=read<int>();
    while(T--)
    {
        int n=read<int>();
        int m=read<int>();
        tree.assign(n<<2,0);
        cgq.assign(n<<2,{});
        cnt.assign(m+1,0);
        build(1,0,n-1);
        res=0;
        for(int i=1;i<=m;++i)
        {
            int l=read<int>();
            int r=read<int>();
            cnt[i]=r-l+1;
            if(r==l)// 初始为 1 直接加入
            {
                res+=(ll)i*i;
            }
            findcgq(1,0,n-1,l,r,i);
        }
        printf("%lld ",res);
        for(int i=1;i<=n;++i)
        {
            int a=read<int>();
            a=(a+res)%n;
            upd(1,0,n-1,a);
            // res 会在 upd 时更新，直接输出即可
            printf("%lld ",res);
        }
        putchar('\n');
    }
}
template<typename T>
T read()
{
    int c=getchar();
    bool fu=false;
    while(!isdigit(c))
    {
        if(c=='-') fu=true;
        c=getchar();
    }
    T x=0;
    while(isdigit(c))
    {
        x=(x<<3)+(x<<1)+(c^48);
        c=getchar();
    }
    return fu?-x:x;
}
```
