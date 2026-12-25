这是一道~~可癌~~的三维偏序题目。

### 前置知识

- [三维偏序](https://www.luogu.com.cn/article/nl6r7elc)

### 思路

为了~~好写~~方便理解，我们设 $l$ 为 $a$、$s$ 为 $b$、$w$ 为 $c$、$a$ 为 $d$，并将 $b$、$c$、$d$ 离散化。

把题面提炼出来，变为求最长的按 $a$ 排序后满足以下条件的子序列：

- $d_{i} \le b_{i + 1}$
- $c_{i} \le d_{i + 1}$

算上 $a$ 一共是三维，所以是三维偏序模板题，注意在处理完左区间和左区间对右区间的贡献后要再按 $a$ 排序，排完后再处理右区间。

时间复杂度 $O(n \log^{2} n)$。

### Code


```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 1e5 + 5,M = 3 * N;
struct node{
    int a,b,c,d,id;
} e[N];
int n,maxn,ans[N],maxx;
vector<int> num;
namespace Bit{
    int maxx[M];
    void add(int x,int v){
        for(;x <= maxn;x += x & -x){
            maxx[x] = max(maxx[x],v);
        }
    }
    void clear(int x){
        for(;x <= maxn;x += x & -x){
            maxx[x] = 0;
        }
    }
    int query(int x){
        int res = 0;
        for(;x;x -= x & -x){
            res = max(res,maxx[x]);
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
    sort(e + l,e + mid + 1,[](node a,node b){
        return a.d < b.d;
    });
    sort(e + mid + 1,e + r + 1,[](node a,node b){
        return a.b < b.b;
    });
    int p = l,q = mid + 1;
    while(p <= mid and q <= r){
        if(e[p].d <= e[q].b){
            Bit::add(e[p].c,ans[e[p].id]);
            p ++;
        }else{
            ans[e[q].id] = max(ans[e[q].id],Bit::query(e[q].d) + 1);
            q ++;
        }
    }
    while(p <= mid){
        Bit::add(e[p].c,ans[e[p].id]);
        p ++;
    }
    while(q <= r){
        ans[e[q].id] = max(ans[e[q].id],Bit::query(e[q].d) + 1);
        q ++;
    }
    for(int i = l;i <= mid;i ++){
        Bit::clear(e[i].c);
    }
    sort(e + l,e + r + 1,[](node a,node b){
        return a.a < b.a;
    });
    cdq(mid + 1,r);
}
int main(){
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cout.tie(nullptr);
    cin >> n;
    for(int i = 1;i <= n;i ++){
        cin >> e[i].a >> e[i].b >> e[i].c >> e[i].d;
        e[i].id = i;
        num.push_back(e[i].b);
        num.push_back(e[i].c);
        num.push_back(e[i].d);
    }
    sort(num.begin(),num.end());
    num.erase(unique(num.begin(),num.end()),num.end());
    maxn = num.size();
    for(int i = 1;i <= n;i ++){
        e[i].b = lower_bound(num.begin(),num.end(),e[i].b) - num.begin() + 1;
        e[i].c = lower_bound(num.begin(),num.end(),e[i].c) - num.begin() + 1;
        e[i].d = lower_bound(num.begin(),num.end(),e[i].d) - num.begin() + 1;
    }
    sort(e + 1,e + n + 1,[](node a,node b){
        return a.a < b.a;
    });
    for(int i = 1;i <= n;i ++){
        ans[i] = 1;
    }
    cdq(1,n);
    for(int i = 1;i <= n;i ++){
        maxx = max(maxx,ans[i]);
    }
    cout << maxx;
    return 0;
}
```
