## Solution

首先考虑 $k = 0$ 的情况，需要支持区间赋值和查询区间最长相等子段长度，可以使用线段树或分块维护，本文使用线段树做法。

线段树的每个节点需要储存左端点值 $lv$，右端点值 $rv$，区间长度 $len$，最长相等前缀长度 $lmx$，最长相等后缀长度 $rmx$，以及区间最长相等子段长度 $mx$。

区间合并的操作比较板，可以参考代码。

此时 $ans = mx$。

然后考虑 $k>0$ 的情况。举个例子，对于以下序列：

$$
1,2,3,4,5,6
$$

当中断点 $p = 2$ 时，原序列变为：

$$
2,1,6,5,4,3
$$

感性理解为将序列从 $p$ 的位置断开，并将断开后序列的前后缀拼接在一起。

所以当 $k=1$ 且 $lv=rv$ 时（此时可以将区间最长前后缀拼接在一起作为答案）。

$$
ans = \max\{mx,\min\{len,lmx+rmx\}\}
$$

这里需要注意 $lmx+rmx$ 要与区间长度 $len$ 取 $\min$，否则区间元素全部相等时会错掉。

可以发现，如果将序列理解成环，进行 $k$ 次操作后，得到的环仍是本质相同的。

所以对于任意 $k>0$，答案一定与 $k=1$ 时的答案相等。

按 $k$ 值分两种情况求答案即可。

### Code

```cpp
#include <bits/stdc++.h>
#define ll long long
#define mid (l+r>>1)
#define ls (p<<1)
#define rs (p<<1|1)
using namespace std;
constexpr int N = 8e5+5;
int n,m,tag[N];
struct data{
    int len,lv,rv,mx,lmx,rmx;
    data operator+(const data&o)const{
        return{
            len+o.len,
            lv,
            o.rv,
            max(max(mx,o.mx),(rv==o.lv?rmx+o.lmx:0)),
            (rv==o.lv&&lmx==len)?(len+o.lmx):lmx,
            (rv==o.lv&&o.rmx==o.len)?(o.len+rmx):o.rmx
        };
    }
}d[N];
void push_up(int l,int r,int p){
    d[p] = d[ls]+d[rs];
}
void push_down(int l,int r,int p){
    if(!tag[p]) return;
    int v = tag[p];
    d[ls] = {mid-l+1,v,v,mid-l+1,mid-l+1,mid-l+1};
    d[rs] = {r-mid,v,v,r-mid,r-mid,r-mid};
    tag[ls] = tag[rs] = v;
    tag[p] = 0;
}
void build(int l,int r,int p){
    if(l==r){
        int x;
        cin>>x;
        d[p] = {1,x,x,1,1,1};
        return;
    }
    build(l,mid,ls);
    build(mid+1,r,rs);
    push_up(l,r,p);
}
void upd(int s,int t,int l,int r,int p,int v){
    if(s<=l&&r<=t){
        d[p] = {r-l+1,v,v,r-l+1,r-l+1,r-l+1};
        tag[p] = v;
        return;
    }
    push_down(l,r,p);
    if(s<=mid) upd(s,t,l,mid,ls,v);
    if(t>mid) upd(s,t,mid+1,r,rs,v);
    push_up(l,r,p);
}
data qry(int s,int t,int l,int r,int p){
    if(s<=l&&r<=t) return d[p];
    push_down(l,r,p);
    if(mid>=t) return qry(s,t,l,mid,ls);
    if(mid<s) return qry(s,t,mid+1,r,rs);
    return qry(s,t,l,mid,ls)+qry(s,t,mid+1,r,rs);
}
int main()
{
    ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
    cin>>n>>m;
    build(1,n,1);
    while(m--){
        char op;
        int l,r,k;
        cin>>op>>l>>r>>k;
        if(op=='R') upd(l,r,1,n,1,k);
        else{
            data res = qry(l,r,1,n,1);
            int ans = res.mx;
            if(k&&res.lv==res.rv) ans = max(ans,min(res.len,res.lmx+res.rmx));
            cout<<ans<<'\n';
        }
    }
    return 0;
}
```
