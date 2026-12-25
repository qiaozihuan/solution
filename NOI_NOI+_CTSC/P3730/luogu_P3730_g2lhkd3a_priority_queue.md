一种不太一样的思路。

首先观察题目发现可以用莫队做。

然后我们发现可以用两个数组 $O(1)$ 维护基础的单个股票的热度和每种热度的股票个数。

具体地我们可以定义一下两个数组：

$cnt_i$ 表示股票 $i$ 的热度。

$cntc_i$ 表示有 $cntc_i$ 个股票的热度为 $i$ 。

随后我们需要注意到 $cntc$ 数组中不为 $0$ 的位置最多只有大约 $\sqrt{n}$ 个。

这是因为交易的人只有 $n$ 个，而每次想要有一个新的 $cntc_i$ 就要至少有 $i$ 个人来买，导致最后所需的交易的个数就至少为 $1+2+3 \ldots +k$ ，其中 $k$ 为 $cntc$ 数组中不为 $0$ 的位置。

需要更详细的证明可以查看 [P12029 [USACO25OPEN] Election Queries G](https://www.luogu.com.cn/problem/P12029) 题解区，本题和P12029具有一定的相似性。

回到本题做法上来，我们可以用一个vector把可能不为 $0$ 的 $cntc_i$ 记录下来，总计大约 $O(n\sqrt{n})$ 个。

然后去重去掉 $cntc_i$ 为 $0$ 的再排序，遍历这个vector计算出答案这道题就做完了。

在 $n, q$ 同阶的情况下，最终时间复杂度为 $O(n\sqrt{n}\log{n})$，具体实现细节看代码。

虽然看着很慢，但是由于排序跑得飞快以及很难卡满 $\sqrt{n}$ 的复杂度所以最慢的点只用了252ms就跑过去了。

[提交记录](https://www.luogu.com.cn/record/286026095)
::::info[代码]
代码2.03KB

```cpp
#include <bits/stdc++.h>
using namespace std;
#define fir first
#define sec second
#define low_b lower_bound
#define upp_b upper_bound
template <class Vec_T>
using vc=vector<Vec_T>;

int bl;
struct node{
    int l, r, k, id;
    bool operator<(const node &a) const{
        return (l/bl) < (a.l/bl) || ((l/bl) == (a.l/bl) && r < a.r);
    }
};
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    int n, q;
    cin >> n >> q;
    bl=sqrt(n);
    vc<int> a(n+1);
    map<int, int> mp;
    int tot=0;
    for(int i=1;i <= n;i++){
        cin >> a[i];
        if(!mp.count(a[i])) mp[a[i]]=++tot;
        a[i]=mp[a[i]];
    }
    vc<node> ask;
    for(int i=1;i <= q;i++){
        int l, r, k;
        cin >> l >> r >> k;
        ask.push_back({l, r, k, i});
    }
    sort(ask.begin(), ask.end());
    vc<int> cntc(n+1), cnt(n+1), vec;
    auto add=[&](int x){
        cnt[x]++;
        cntc[cnt[x]]++;
        if(cnt[x] != 0 && cntc[cnt[x]] == 1) vec.push_back(cnt[x]);
        cntc[cnt[x]-1]--;
    };
    auto del=[&](int x){
        cnt[x]--;
        cntc[cnt[x]]++;
        if(cnt[x] != 0 && cntc[cnt[x]] == 1) vec.push_back(cnt[x]);
        cntc[cnt[x]+1]--;
    };
    vc<bool> tmp(n+1);
    auto query=[&](int k){
        vc<int> nv;
        for(int x : vec){
            if(tmp[x] || x == 0) continue;
            else if(cntc[x] == 0) continue;
            else{
                tmp[x]=1;
                nv.push_back(x);
            }
        }
        for(int x : vec){
            tmp[x]=0;
        }
        sort(nv.begin(), nv.end());
        int cnt2=0;
        for(int x : nv){
            cnt2+=cntc[x];
            if(cnt2 >= k){
                vec=nv;
                return x;
            }
        }
        vec=nv;
        return -1;
    };
    int l=1, r=0;
    vc<int> ans(q+1);
    for(auto x : ask){
        while(r < x.r) add(a[++r]);
        while(x.l < l) add(a[--l]);
        while(r > x.r) del(a[r--]);
        while(x.l > l) del(a[l++]);
        ans[x.id]=query(x.k);
    }
    for(int i=1;i <= q;i++) cout << ans[i] << "\n";
}
```

::::
