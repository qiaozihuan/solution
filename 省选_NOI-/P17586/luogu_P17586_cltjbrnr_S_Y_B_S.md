## Solution

好题，我爱数据结构。

### 题意

给定一个长度为 $n$ 的 $01$ 序列 $a$，支持区间翻转操作，区间查询操作。

:::info[区间答案的定义]
区间 $[l,r]$ 的答案定义如下：

对于所有 $l\le i\le r$，从 $a_i$ 开始，若当前位置为 $0$，则访问左边第一个未被访问的位置，否则访问右边第一个未被访问的位置，直到离开该区间，本次操作访问的点数记为 $w_i$。  
该区间的答案即为 $\sum w_i$。
:::

### 思路

首先考虑单次查询操作（假设当前区间为 $[1,n]$）。

同时考虑所有起点，根据题意，任意时刻的已访问位置一定构成一个连续区间。

设 $Z_k$ 为前 $k$ 个数中 $0$ 的个数，$O_k$ 为后 $k$ 个数中 $1$ 的个数。

对访问过程归纳可得，若要使访问的点数至少为 $k$，当且仅当起点位于 $(Z_{k-1},n-O_{k-1}]$ 中，即：

$$
w_i\ge k\Longleftrightarrow Z_{k-1}<i\le n-O_{k-1}
$$

这些位置的数量即为 $n-Z_{k-1}-O_{k-1}$。

因为：

$$
\sum w_i=\sum_{k=1}^n\#\{i:w_i\ge k\}
$$

所以可以得到：

$$
\sum_i w_i=\sum_{k=1}^n\bigl(n-Z_{k-1}-O_{k-1}\bigr).
$$

合并贡献得到，对一个位置 $i$ 来说，若 $a_i$ 为 $0$，则贡献为 $i$，否则为 $n-i+1$。

假设区间为全 $0$，贡献为 $\sum_i^n i$，即 $\dfrac{n(n+1)}{2}$。

设其中 $1$ 的数量为 $cnt$，这些 $1$ 的位置（下标）之和为 $pos$。

答案则为 $\dfrac{n(n+1)}{2}+(n\times cnt-pos+cnt)-pos$。

整理，答案即为：

$$
\dfrac{n(n+1)}{2}+(n+1)cnt-2pos
$$

再将其将其推广到区间 $[l,r]$。

答案即为：

$$
\boxed{\displaystyle \frac{(r-l+1)(r-l+2)}2+(l+r)cnt-2pos}
$$

由于本题还需要支持区间翻转操作，所以使用线段树维护。

节点只需要存上文中提到的 $cnt$ 和 $pos$。

时间复杂度 $O(n+q\log n)$，空间复杂度 $O(n)$。

### Code

代码仅作参考，可以标记永久化或者使用非递归线段树来减小常数。

```cpp
#include <bits/stdc++.h>
#define ll long long
#define mid (l+r>>1)
#define ls (p<<1)
#define rs (p<<1|1)
using namespace std;
const int N = 1e6+5;
int n,q,tag[N<<2];
struct data{
    int cnt;
    ll pos;
    data operator+(const data&o)const{
        return{
            cnt+o.cnt,
            pos+o.pos
        };
    }
}d[N<<2];
void chg(int l,int r,int p){
    d[p] = {r-l+1-d[p].cnt,(ll)(l+r)*(r-l+1)/2-d[p].pos};
}
void push_down(int l,int r,int p){
    if(!tag[p]) return;
    tag[ls]^=tag[p],tag[rs]^=tag[p];
    chg(l,mid,ls);
    chg(mid+1,r,rs);
    tag[p] = 0;
}
void build(int l,int r,int p){
    if(l==r){
        int x;
        cin>>x;
        return d[p] = {x==1,(x==1?l:0)},void();
    }
    build(l,mid,ls);
    build(mid+1,r,rs);
    d[p] = d[ls]+d[rs];
}
void mdf(int s,int t,int l,int r,int p){
    if(s<=l&&r<=t){
        chg(l,r,p);
        tag[p]^=1;
        return;
    }
    push_down(l,r,p);
    if(s<=mid) mdf(s,t,l,mid,ls);
    if(mid<t) mdf(s,t,mid+1,r,rs);
    d[p] = d[ls]+d[rs];
}
data qry(int s,int t,int l,int r,int p){
    if(s<=l&&r<=t) return d[p];
    push_down(l,r,p);
    if(t<=mid) return qry(s,t,l,mid,ls);
    if(mid<s) return qry(s,t,mid+1,r,rs);
    return qry(s,t,l,mid,ls)+qry(s,t,mid+1,r,rs);
}
int main()
{
    ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
    cin>>n>>q;
    build(1,n,1);
    while(q--){
        int op,l,r;
        cin>>op>>l>>r;
        if(op==1) mdf(l,r,1,n,1);
        else{
            data res = qry(l,r,1,n,1);
            ll cnt = res.cnt,pos = res.pos;
            cout<<(ll)(r-l+1)*(r-l+2)/2+(ll)(l+r)*cnt-2*pos<<'\n';
        }
    }
    return 0;
}
```

如有难以理解的地方或笔误请私信我，都看到这了点个赞再走吧。

----

upd on 2026-10-09 修正了一处笔误。
