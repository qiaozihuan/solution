## 思路

首先思考一下怎样的子集 $A$ 满足要求，可以完成排序。

首先，$A$ 以外的元素的相对顺序无法改变，因此 $\complement A$ 一定得是一个上升的子序列。

其次，我们注意到 $A$ 中相邻元素显然一定可以通过操作交换位置，也就是说 $A$ 中的元素一定可以完成排序。

综上， $A$ 满足要求的充要条件就是 $\complement A$ 是一个上升的子序列。

那要 $A$ 的长度最小，那 $\complement A$ 就是一个 LIS。

然后是字典序，那 $A$ 的字典序越小，$\complement A$ 的字典序越大。至此，问题转换为求原序列字典序第 $K$ 大的 LIS。

这个就很简单了，用树状数组求出每个数作为开头的 LIS 长度以及方案数，然后逐渐压缩范围，一位一位确定答案即可。

时间复杂度 $\mathcal{O}(n\log n)$。

## 代码

注意最后算完答案要取补集。  
时刻注意计算过程中的数值与 $K$ 取 $\min$ 防止溢出。

:::success[[Code](https://www.bilibili.com/video/BV1o7wqzpErD/)]
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
typedef pair <ll, ll> pii;
const int N = 1e6 + 10;

ll n, K;
struct BIT{
    ll len[N], cnt[N];
    int inline lowbit(int k){return k & -k;}
    void add(int k, ll l, ll c){
        for(; k <= n; k += lowbit(k)){
            if(len[k] < l) len[k] = l, cnt[k] = c;
            else if(len[k] == l) cnt[k] = min(K, cnt[k] + c);
        }
    }
    pii query(int k){
        ll l = 0, c = 0;
        for(; k; k -= lowbit(k)){
            if(l < len[k]) l = len[k], c = cnt[k];
            else if(l == len[k]) c = min(cnt[k] + c, K);
        }        
        return {l, c};
    }
}T;

struct node{
    ll id, w, pos;
}a[N];
bool cmp(node p, node q){
    return p.w > q.w;
}
bool cmp2(node p, node q){
    return p.id > q.id;
}
vector <node> num[N];
bool vis[N];
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);

    cin >>n>>K;
    for(int i = 1; i <= n; i ++){
        cin >>a[i].w;
        a[i].id = i;
    }
    sort(a + 1, a + 1 + n, cmp);
    
    ll mxl = 0;
    for(int i = 1; i <= n; i ++){
        auto [l, c] = T.query(n - a[i].id + 1);
        l ++;
        if(c == 0) c = 1;
        T.add(n - a[i].id + 1, l, c);
        mxl = max(mxl, l);
        num[l].push_back((node){a[i].w, c, a[i].id});
    }
    for(int i = 1; i <= n; i ++) sort(num[i].begin(), num[i].end(), cmp2);
    int pos = 0;
    for(int i = mxl; i >= 1; i --){
        for(auto j : num[i]){
            if(j.pos < pos) continue;
            if(j.w < K) K -= j.w;
            else{
                vis[j.id] = 1;
                pos = j.pos;
                break;
            }
        }
    }
    cout <<n - mxl<<"\n";
    for(int i = 1; i <= n; i ++){
        if(!vis[i]) cout <<i<<"\n";
    }
    
    return 0;
}
```
:::
