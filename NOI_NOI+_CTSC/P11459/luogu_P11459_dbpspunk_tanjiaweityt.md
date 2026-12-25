## 题意
给定长为 $n$ 的字符串，仅由 `M` 和 `O` 构成。将其反转需要花费 $c_i$ 的代价。  
给定 $L$，定义一个哞就是 `M` 后接 $L-1$ 个 `O`。对于每个正整数 $v\in[1,\lfloor N/L \rfloor]$，求出让序列里有 $v$ 个哞的最小代价。  

## 思路
因为任意两个哞不能相交，所以考虑区间 dp。  
记 $w_i$ 表示产生一个以 $i$ 为**最后一个位置**的哞的最小代价，显然原本就是哞的末尾满足 $w_i=0$。  

设 $f_{I,j}$ 表示区间 $I$ 内造出 $j$ 个哞的最小代价，考虑分治求解，每次从两个子区间递归后返回一张子区间的*答案表* $f_{[l,r]}$，其**下标**对应搞出**相应数量**的哞的最小代价。

考虑分治过程中如何从子区间 $I_L,I_R$ 转移答案：  
- 如果没有一个哞跨过两个子区间的切口，则 $f_{I,k} = \min\limits_{x+y=k}(f_{I_L,x}+f_{I_R,y})$。
- 如果有一个哞跨过两个子区间的切口。我们考虑维护 $F_{l,r}^{a,b}$ 表示在区间 $[l,r]$ 中，左、右端点分别**删掉** $a,b$ 个后得到的 $f_{I}$，实际上这里等价于 $f_{l+a,r-b}$。当有一个哞在切口处左边 $d$ 的位置时，可以选择从左子表 $F_{l,mid}^{0,d}$ 和右子表 $F_{mid+1,r}^{L-d,0}$ 中同上转移出 $v-1$ 个哞，再加上 $w_{mid+L-d}$（这里 $d\in(1,L)$）。

显然不可能有超过一个哞跨过切口。

综上，从子区间转移答案时有以下选择：
|切口情况|左子表       |右子表       |答案        |
|:--:|:--------:|:--------:|:--------:|
|**无跨切口**|$F_{l,mid}^{0,0}$|$F_{mid+1,r}^{0,0}$|直接计算结果    |
|**有跨切口**|$F_{l,mid}^{0,d}$|$F_{mid+1,r}^{L-d,0}$|选出 $v-1$ 个的结果之上再加上 $w_{mid+L-d}$|

因为 $L$ 非常小，所以当前区间计算答案的时候直接**一并计算** $F_{l,r}^{a,b}$ 即可，同时应将上面左、右子表删除的边界改为相应的边界。  
一共只会有 9 个答案表，则单个区间空间复杂度为 $O(len)$，即每层空间为 $O(n)$。

## 
现在我们知道了如何转移答案，但是如果直接暴力转移答案，时间会达到 $n^2$ 级。所以还需要优化转移。

我们先仅考虑较简单的无跨切口的情况，此时转移式子为：
$$f_{I,k} = f_{I_L,x}+f_{I_R,y}$$  
如果我们尝试**仅**在左边加一个名额，考虑当前答案的变化量：
$$\Delta=f_{I_L,x+1}-f_{I_L,x}$$  
在右边同理。  

这时候我们希望存在这么一种方式转移：  
固定区间的答案表存在**凸性**，即相邻两项的差分单调不降，这时候我们可以直接维护左右两个子区间的最小值，每次从当前区间的**上一个答案**转移，加入左右子区间中差分更小的答案。  

这样，我们能保证前面得到的答案肯定每次都是最小的，而且不会导致以后答案变得不优。

##
我们考虑证明这个猜想的正确性：  
我们要证：
$$f_{I,k+1}-f_{I,k} \ge f_{I,k}-f_{I,k-1}$$
移项可得：
$$f_{I,k+1}+f_{I,k-1} \ge 2f_{I,k}$$

我们考虑区间内选了 $k-1,k+1$ 的**方案**分别为 $A,B$。显然同一个方案内的哞不可能相交，于是每个哞**至多**与另一个方案的另外**两个**哞相交。  
我们考虑建一张二分图，相交的点互相连边，易知所有点的度数至多为 $2$。  
同一个联通块内，属于 $B$ 的点和属于 $A$ 的点**数量之差**不超过 $1$。而因为 $|B| = |A|+2$，因此至少存在两个联通块满足属于 $B$ 的点比属于 $A$ 的点多 $1$。  
我们取任意一个这样的联通块，考虑将其中的点都**交换归属**，即将 $A$ 中的点与 $B$ 中的点互换。显然这样不会影响选取的合法性，因为如果交换之后的哞和之前的某个重合了，那它们就是联通的，则这个点会被换到对面去。  

互换之后，$|A|,|B|$ 的增量分别为 $+1,-1$，则现在 $|A'|=|B'|=k$，而代价总和不变。记选 $A$ 的代价为 $C(A)$，故：
$$
\begin{aligned}
& \ \ \ \ \ \ C(A') \ge f_{I,k},C(B') \ge f_{I,k} \\
& \Rightarrow C(A)+C(B)=C(A')+C(B') \ge 2f_{I,k} \\
& \Rightarrow f_{I,k-1}+f_{I,k+1}\ge 2f_{I,k}
\end{aligned}
$$

##
综上，我们推出了一个区间的答案具有**凸性**，于是可以维护**双指针**按左右子区间贡献从小到大转移。当区间大小小于 $2L$ 时，直接暴力枚举 $a,b$ 计算答案：
- 造出 $0$ 个的代价就是 $0$。
- 造出一个的代价直接枚举区间计算答案即可。
- 当且仅当区间长度为 $2L$ 时，存在造出两个哞的方式，设去掉左右两边 $a,b$ 之后的区间为 $[u,v]$，代价为 $w_{u+L-1}+w_{v}$。

##
每个区间转移时间为 $O(len)$，每层时间为 $O(n)$，一共 $\log n$ 层，故总体时间复杂度 $O(n\log n)$，由于每层计算完之后空间可直接释放，所以空间复杂度 $O(n)$。

::::success[大份代码]
```cpp line-numbers
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define valt(tm,a,b) tm.res[a][b]
#define deltaX(tm,a,b,ind) ((tm).res[a][b][ind+1] - (tm).res[a][b][ind])

const int N = 3e5+5;
const int INF = 1e18;
int L,n,K;
int a[N],c[N];
int w[N];

struct tmp{
    vector<int> res[4][4];
};

tmp solve(int l,int r)
{
    if(r-l+1 <= 2*L)
    {
        tmp res;
        for(int a=0;a<=L;a++)
        {
            for(int b=0;b<=L;b++)
            {
                int u=l+a,v=r-b;
                res.res[a][b].push_back(0);
                if(v-u+1 < L)   continue;
                int minx = INF;
                for(int i=l+a+L-1;i<=r-b;i++)
                {
                    minx = min(minx,w[i]);
                }
                res.res[a][b].push_back(minx);
                if(v-u+1 == 2*L)
                {
                    res.res[a][b].push_back(w[l+a+L-1]+w[r-b]);
                }
            }
        }
        return res;
    }
    int mid = l+r>>1;
    tmp lres = solve(l,mid);
    tmp rres = solve(mid+1,r);

    tmp res;
    for(int a=0;a<=L;a++)
    {
        for(int b=0;b<=L;b++)
        {
            auto& vt = res.res[a][b];
            int u=l+a,v=r-b;
            vt.push_back(0);
            // nx
            int lx = 0,rx = 0;
            while(lx+1 < valt(lres,a,0).size() || rx+1 < valt(rres,0,b).size())
            {
                if(rx+1 == valt(rres,0,b).size() || (lx+1 < valt(lres,a,0).size() && deltaX(lres,a,0,lx) < deltaX(rres,0,b,rx)))
                {
                    vt.push_back(vt[vt.size()-1] + deltaX(lres,a,0,lx));
                    lx++;
                }
                else
                {
                    vt.push_back(vt[vt.size()-1] + deltaX(rres,0,b,rx));
                    rx++;
                }
            }
            //1x
            for(int d=1;d<L;d++)
            {
                if(mid-d+1 < u || mid+L-d > v)  continue;
                vector<int> vt1;
                vt1.push_back(0);
                vt1.push_back(w[mid+L-d]);
                lx = 0;rx = 0;
                while(lx+1 < valt(lres,a,d).size() || rx+1 < valt(rres,L-d,b).size())
                {
                    if(rx+1 == valt(rres,L-d,b).size() || (lx+1 < valt(lres,a,d).size() && deltaX(lres,a,d,lx) < deltaX(rres,L-d,b,rx)))
                    {
                        vt1.push_back(vt1[vt1.size()-1] + deltaX(lres,a,d,lx));
                        lx++;
                    }
                    else
                    {
                        vt1.push_back(vt1[vt1.size()-1] + deltaX(rres,L-d,b,rx));
                        rx++;
                    }
                }
                if(vt.size() < vt1.size())  vt.resize(vt1.size(),INF);
                for(int i=1;i<vt1.size();i++)
                {
                    vt[i] = min(vt[i],vt1[i]);
                }
            }
        }
    }
    return res;
}

void solvew(int i)
{
    if(L == 3)
    {
        w[i] += (a[i]   == 0 ? 0:c[i]);
        if(i > 1)
            w[i] += (a[i-1] == 0 ? 0:c[i-1]);
        if(i > 2)
            w[i] += (a[i-2] == 1 ? 0:c[i-2]);
    }
    if(L == 2)
    {
        w[i] += (a[i]   == 0 ? 0:c[i]);
        if(i > 1)
            w[i] += (a[i-1] == 1 ? 0:c[i-1]);
    }
    if(L == 1)
    {
        w[i] += (a[i]   == 1 ? 0:c[i]);
    }
}

signed main()
{
    cin>>L>>n;
    K = n/L;
    for(int i=1;i<=n;i++)
    {
        char t;
        cin>>t;
        if(t == 'M')    a[i]=1;
    }
    for(int i=1;i<=n;i++)
    {
        cin>>c[i];
        solvew(i);
    }
    tmp ans = solve(1,n);
    for(int k=1;k<=K;k++)
    {
        cout<<ans.res[0][0][k]<<endl;
    }
    return 0;
}
```
::::
