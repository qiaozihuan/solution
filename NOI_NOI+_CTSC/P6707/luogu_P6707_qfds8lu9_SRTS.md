# P6707 [COCI 2010/2011 #7] UPIT 题解

## 做法

分块（块状链表）。

## 题意

维护一个数组，要求实现：区间赋值、区间加等差数列、单点插入一个数、查询区间和。

## 解法

首先，如果去掉单点插入，那么就会简单一点，用线段树或分块均可。

插入一个数会导致后面所有数的下标引起变化。此时不好用线段树或静态的分块。

考虑用块状链表维护。

::::info[为什么用块状链表]

因为块状链表是动态的分块，在静态分块的基础上额外支持块的合并与分裂。

因此，插入的时候，如果块的大小插入数字后大于 $2B$，那么就可以分裂成两个块。这样就可以避免一个块过长而暴力变慢退化。

::::

这题有两个难点。

难点一，区间加等差数列。加等差数列其实可以转换成加**一次函数**。

设**块内**第 $i$ 个元素的增量是 $(k + i) \times d$。这个 $k$ 只和该块左端点与修改区间左端点之差有关。

$(k + i) \times d = d \times i + d \times k$，这是一个关于 $i$ 的一次函数。

所以整块加标记可以写成 $a_i \leftarrow a_i + \mathrm{tagk} \times i + \mathrm{tagd}$。其中，$\mathrm{tagk} = d , \mathrm{tagd} = k \times d$。

为什么要转化成一次函数？因为要能**合并**。如果不能合并，每次要先 $O(\sqrt n)$ 下放整块标记，再更新 $O(\sqrt n)$ 个块，一次操作就退化成 $O(n)$。

合并后，就能 $O(1)$ 更新 $O(\sqrt n)$ 个块了。一次函数的叠加很简单。因为 $d_1  i + d_1  k_1 + d_2  i + d_2  k_2 = (d_1 + d_2)i + (d_1 \cdot k_1 + d_2 \cdot k_2)$，直接 $\mathrm{tagk}$ 加上 $d$，$\mathrm{tagd}$ 加上 $k \times d$ 即可。

难点二：标记顺序。

和线段树一样，多个 `tag` 的时候需要考虑各个 `tag` 之间的顺序。

由于赋值会覆盖掉之前的加操作，因此赋值的优先级略高。在处理赋值的 tag 时，要先清空之前的加操作 tag。然后下放标记也注意要先处理赋值标记。

## 实现

::::success[AC 代码]

```cpp
#include <bits/stdc++.h>
#define ll long long

using namespace std;

const int N = 2e5 + 5,M = 500 + 5;
int B;

struct node{
    vector<ll> a;
    ll tag_change,tag_add,sum,tag_k;
};

vector<node> blocks;

inline void push_down(int block_id)
{
    int id = block_id;
    if(blocks[id].tag_change)
    {
        for(int i = 0; i < blocks[id].a.size(); i++)
            blocks[id].a[i] = blocks[id].tag_change;
        blocks[id].tag_change = 0;
    }
    if(blocks[id].tag_k || blocks[id].tag_add)
    {
        for(int i = 0; i < blocks[id].a.size(); i++)
            blocks[id].a[i] += blocks[id].tag_k * i + blocks[id].tag_add;
        blocks[id].tag_k = blocks[id].tag_add = 0;
    }
}

inline void add_tag_change(int block_id,ll d)
{
    int id = block_id;
    blocks[id].tag_change = d;
    blocks[id].tag_add = blocks[id].tag_k = 0;
    blocks[id].sum = d * blocks[id].a.size();
}

inline void add_tag_add(int block_id,ll k,ll d)
{
    int id = block_id;
    ll sz = blocks[id].a.size();
    blocks[id].tag_k += d;
    blocks[id].tag_add += d * k;
    blocks[id].sum += (k + (k + sz - 1)) * sz / 2 * d;
}

inline void update_change(int array_id_L,int array_id_R,ll d) //0-based
{
    int L = array_id_L,R = array_id_R;
    int bL = -1,bR = -1,pyL = -1,pyR = -1;
    int cnt = 0;
    for(int i = 0; i < blocks.size(); i++)
    {
        cnt += blocks[i].a.size();
        if(cnt > L)
        {
            bL = i;
            pyL = L - (cnt - blocks[i].a.size());
            break;
        }
    }
    cnt = 0;
    for(int i = 0; i < blocks.size(); i++)
    {
        cnt += blocks[i].a.size();
        if(cnt > R)
        {
            bR = i;
            pyR = R - (cnt - blocks[i].a.size());
            break;
        }
    }
    if(bL == bR)
    {
        push_down(bL);
        for(int i = pyL; i <= pyR; i++)
        {
            blocks[bL].sum -= blocks[bL].a[i];
            blocks[bL].a[i] = d;
        }
        blocks[bL].sum += d * (pyR - pyL + 1);
    }
    else
    {
        if(pyL != 0)
        {
            push_down(bL);
            for(int i = pyL; i < blocks[bL].a.size(); i++)
            {
                blocks[bL].sum -= blocks[bL].a[i];
                blocks[bL].a[i] = d;
                blocks[bL].sum += d;
            }
            bL ++;
        }
        if(pyR != blocks[bR].a.size() - 1)
        {
            push_down(bR);
            for(int i = 0; i <= pyR; i++)
            {
                blocks[bR].sum -= blocks[bR].a[i];
                blocks[bR].a[i] = d;
                blocks[bR].sum += d;
            }
            bR --;
        }
        for(int i = bL; i <= bR; i++)
            add_tag_change(i,d);
    }
}

inline void update_add(int array_id_L,int array_id_R,ll d)
{
    int L = array_id_L,R = array_id_R;
    int bL = -1,bR = -1,pyL = -1,pyR = -1;
    int cnt = 0;
    for(int i = 0; i < blocks.size(); i++)
    {
        cnt += blocks[i].a.size();
        if(cnt > L)
        {
            bL = i;
            pyL = L - (cnt - blocks[i].a.size());
            break;
        }
    }
    cnt = 0;
    for(int i = 0; i < blocks.size(); i++)
    {
        cnt += blocks[i].a.size();
        if(cnt > R)
        {
            bR = i;
            pyR = R - (cnt - blocks[i].a.size());
            break;
        }
    }
    if(bL == bR)
    {
        push_down(bL);
        for(int i = pyL; i <= pyR; i++)
        {
            blocks[bL].a[i] += d * (i - pyL + 1);
            blocks[bL].sum += d * (i - pyL + 1);
        }
    }
    else
    {
        int cnt = 0;
        if(pyL != 0)
        {
            push_down(bL);
            for(int i = pyL; i < blocks[bL].a.size(); i++)
            {
                blocks[bL].a[i] += d * (i - pyL + 1);
                blocks[bL].sum += d * (i - pyL + 1);
                cnt ++;
            }
            bL ++;
        }
        if(pyR != blocks[bR].a.size() - 1)
        {
            push_down(bR);
            ll k = 0;
            for(int i = pyR; i >= 0; i--)
            {
                blocks[bR].a[i] += d * (R - L + 1 - k);
                blocks[bR].sum += d * (R - L + 1 - k);
                k ++;
            }
            bR --;
        }
        for(int i = bL; i <= bR; i++)
        {
            add_tag_add(i,cnt + 1,d);
            cnt += blocks[i].a.size();
        }
    }
}

inline void split_block(int block_id)
{
    int id = block_id;
    if(blocks[id].a.size() >= 2 * B)
    {
        push_down(id);
        node t;
        t.a.assign(blocks[id].a.begin() + B,blocks[id].a.end());
        t.tag_add = t.tag_change = t.tag_k = t.sum = 0;
        for(int i = 0; i < t.a.size(); i++)
            t.sum += t.a[i];
        blocks[id].a.resize(B);
        blocks[id].sum = 0;
        for(int i = 0; i < blocks[id].a.size(); i++)
            blocks[id].sum += blocks[id].a[i];
        blocks.insert(blocks.begin() + id + 1,t);
    }
}

inline void insert_num(int array_id_C,ll x)
{
    int C = array_id_C;
    int bC = -1,pyC = 0;
    int cnt = 0;
    for(int i = 0; i < blocks.size(); i++)
    {
        cnt += blocks[i].a.size();
        if(cnt > C)
        {
            bC = i;
            pyC = C - (cnt - blocks[i].a.size());
            break;
        }
    }
    if(bC == -1) bC = blocks.size() - 1,pyC = blocks.back().a.size();
    push_down(bC);
    blocks[bC].a.insert(blocks[bC].a.begin() + pyC,x);
    blocks[bC].sum += x;
    split_block(bC);
}

inline ll query(int array_id_L,int array_id_R)
{
    int L = array_id_L,R = array_id_R;
    int bL = -1,bR = -1,pyL = -1,pyR = -1;
    int cnt = 0;
    for(int i = 0; i < blocks.size(); i++)
    {
        cnt += blocks[i].a.size();
        if(cnt > L)
        {
            bL = i;
            pyL = L - (cnt - blocks[i].a.size());
            break;
        }
    }
    cnt = 0;
    for(int i = 0; i < blocks.size(); i++)
    {
        cnt += blocks[i].a.size();
        if(cnt > R)
        {
            bR = i;
            pyR = R - (cnt - blocks[i].a.size());
            break;
        }
    }
    ll res = 0;
    if(bL == bR)
    {
        push_down(bL);
        for(int i = pyL; i <= pyR; i++)
            res += blocks[bL].a[i];
        return res;
    }
    else
    {
        if(pyL != 0)
        {
            push_down(bL);
            for(int i = pyL; i < blocks[bL].a.size(); i++)
                res += blocks[bL].a[i];
            bL ++;
        }
        if(pyR != blocks[bR].a.size() - 1)
        {
            push_down(bR);
            for(int i = 0; i <= pyR; i++)
                res += blocks[bR].a[i];
            bR --;
        }
        for(int i = bL; i <= bR; i++)
            res += blocks[i].sum;
        return res;
    }
}

int main()
{
    ios::sync_with_stdio(false);
    cin.tie(NULL);
    cout.tie(NULL);

    int n,Q;
    cin >> n >> Q;
    B = sqrt(n);
    int len = 0;
    node t;
    t.tag_change = t.tag_add = t.sum = t.tag_k = 0;
    t.a.reserve(B);
    for(int i = 1; i <= n; i++)
    {
        len ++;
        int a;
        cin >> a;
        t.a.push_back(a);
        t.sum += a;
        if(t.a.size() == B)
        {
            blocks.push_back(t);
            t.a.clear();
            t.sum = 0;
            t.tag_change = t.tag_add = t.tag_k = 0;
        }
    }
    if(!t.a.empty())
        blocks.push_back(t);
    while(Q--)
    {
        int opt;
        cin >> opt;
        switch(opt)
        {
            case 1:
            {
                int a,b;
                ll x;
                cin >> a >> b >> x;
                update_change(a - 1,b - 1,x);
                break;
            }
            case 2:
            {
                int a,b;
                ll x;
                cin >> a >> b >> x;
                update_add(a - 1,b - 1,x);
                break;
            }
            case 3:
            {
                int c,x;
                cin >> c >> x;
                insert_num(c - 1,x);
                break;
            }
            case 4:
            {
                int a,b;
                cin >> a >> b;
                cout << query(a - 1,b - 1) << "\n";
            }
        }
    }
    return 0;
}
```


::::

时间复杂度 $O(n \sqrt n)$。

蒟蒻的第一篇紫题题解！

感谢管理员的审核！
