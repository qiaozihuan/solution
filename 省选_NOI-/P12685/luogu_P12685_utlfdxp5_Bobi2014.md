这是一道~~可癌~~的 cdq 分治题目。

### 前置知识

- [cdq 分治](https://oi-wiki.org/misc/cdq-divide/)
- [离散化](https://oi-wiki.org/misc/discrete/)

### 思路

首先把身高离散化。

把交换 $x$ 和 $y$，变为删除 $x$ 和 $y$，再添加 $x$ 和 $y$，一个结构体维护以下内容：

- $w$，值为 $1$ 或 $-1$，表示添加或删除。
- $ti$，表示时间。
- $pos$，表示位置。
- $val$，表示值。

接下来就是简单的三维偏序了，时间复杂度 $O(n \log^{2} n)$。

### Code


```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 1e6 + 5,M = 2e5 + 5;
struct node{
    int w,ti,pos,val;
} e1[N],e2[N],t[N];
int n,Q,cnt,ti,h[M],tmp[M];
ll ans[M];
namespace Bit{
    int sum[N];
    void add(int x,int v){
        for(;x <= n;x += x & -x){
            sum[x] += v;
        }
    }
    int query(int x){
        int res = 0;
        for(;x > 0;x -= x & -x){
            res += sum[x];
        }
        return res;
    }
}
void cdq(int l,int r){
    if(l == r){
        return;
    }
    int mid = (l + r) >> 1;
    cdq(l,mid);
    cdq(mid + 1,r);
    int p = l,q = mid + 1,cnt = 0;
    while(p <= mid and q <= r){
        if(e1[p].pos < e1[q].pos){
            Bit::add(e1[p].val,e1[p].w);
            t[++cnt] = e1[p ++];
        }else{
            ans[e1[q].ti] += (ll)((Bit::query(n) - Bit::query(e1[q].val)) * e1[q].w);
            t[++cnt] = e1[q ++];
        }
    }
    while(p <= mid){
        Bit::add(e1[p].val,e1[p].w);
        t[++cnt] = e1[p ++];
    }
    while(q <= r){
        ans[e1[q].ti] += (ll)((Bit::query(n) - Bit::query(e1[q].val)) * e1[q].w);
        t[++cnt] = e1[q ++];
    }
    for(int i = l;i <= mid;i ++){
        Bit::add(e1[i].val,-e1[i].w);
    }
    for(int i = l;i <= r;i ++){
        e1[i] = t[i - l + 1];
    }
    p = l,q = mid + 1,cnt = 0;
    while(p <= mid and q <= r){
        if(e2[p].pos > e2[q].pos){
            Bit::add(e2[p].val,e2[p].w);
            t[++cnt] = e2[p ++];
        }else{
            ans[e2[q].ti] += (ll)((Bit::query(e2[q].val - 1)) * e2[q].w);
            t[++cnt] = e2[q ++];
        }
    }
    while(p <= mid){
        Bit::add(e2[p].val,e2[p].w);
        t[++cnt] = e2[p ++];
    }
    while(q <= r){
        ans[e2[q].ti] += (ll)((Bit::query(e2[q].val - 1)) * e2[q].w);
        t[++cnt] = e2[q ++];
    }
    for(int i = l;i <= mid;i ++){
        Bit::add(e2[i].val,-e2[i].w);
    }
    for(int i = l;i <= r;i ++){
        e2[i] = t[i - l + 1];
    }
}
signed main(){
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cout.tie(nullptr);
    cin >> n;
    for(int i = 1;i <= n;i ++){
        cin >> h[i];
        tmp[i] = h[i];
    }
    sort(tmp + 1,tmp + n + 1);
    for(int i = 1;i <= n;i ++){
        h[i] = lower_bound(tmp + 1,tmp + n + 1,h[i]) - tmp;
        e1[++cnt] = {1,0,i,h[i]};
        e2[cnt] = e1[cnt];
    }
    cin >> Q;
    while(Q --){
        int x,y;
        cin >> x >> y;
        e1[++cnt] = {-1,++ti,x,h[x]};
        e2[cnt] = e1[cnt];
        e1[++cnt] = {-1,ti,y,h[y]};
        e2[cnt] = e1[cnt];
        e1[++cnt] = {1,ti,x,h[y]};
        e2[cnt] = e1[cnt];
        e1[++cnt] = {1,ti,y,h[x]};
        e2[cnt] = e1[cnt];
        swap(h[x],h[y]);
    }
    cdq(1,cnt);
    for(int i = 1;i <= ti;i ++){
        ans[i] += ans[i - 1];
    }
    for(int i = 0;i <= ti;i ++){
        cout << ans[i] << '\n';
    }
    return 0;
}
```
