给一个比较暴力的动态开点线段树做法。

## 思路

首先看一下这个最终的答案区间的极差，如果这个极差 $<k$ 那么是肯定可以再往左右拓展的，因此最后 $[l,r]$ 区间要么就是 $[1,n]$ 要么极差 $=k$，实现上先把 $[1,n]$ 特判掉。

一开始还是推式子，把三种颜色的出现次数求一个前缀和先，然后通过枚举确定最终答案区间每个颜色出现次数的大小关系。

然后记 $p$ 为前缀和，对于最终区间 $[l, r]$，要满足：

$$
p_{1,r} - p_{1,l-1} \ge p_{2,r} - p_{2,l-1} \ge p_{3,r} - p_{3,l-1} \\ 
p_{1,r} - p_{1,l-1} - (p_{3,r} - p_{3,l-1}) = k
$$

然后和大部分解法一样，换元，设 $a_i = p_{1, i} - p_{2, i},b_i = p_{1, i} - p_{3, i},c_i = p_{3, i} - p_{2, i}$。

然后接下来化简和消元，最后解出来的限制是：

$$
b_r \in [b_{l-1},b_{l-1} + k]\\
a_r = a_{l-1} + k
$$

---

好！到了这里，我们明显可以直接暴力枚举左端点 $l$，然后想办法快速找出满足条件的最大右端点 $r$，这里我们上线段树。

把所有的 $a_i$ 做一个离散化，然后以 $a_i$ 为下标开桶，把 $b_i$ 扔进桶里面，按照 $b_i$ 排序。

这样询问就变成了查询某一个桶内，某一个区间的最大的 $i$，动态开点线段树维护区间 $\max$ 即可。

时间复杂度 $\mathcal{O}(n \log n)$，常数略大。

## 代码

有点细节。

:::success[[Code](https://www.bilibili.com/video/BV1oyhM6AETw)]
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
typedef pair <int, int> pii;
#define lson tr[id][k].ls
#define rson tr[id][k].rs
const int N = 2e5 + 10;

int n, k;
int c[N], pre[N][5], a[N], b[N], aa[N], ori[N];

vector <pii> pos[N];

struct SegT{
    struct node{
        int l, r;
        int id, ls, rs;
        int maxn;
    };
    int idx[N];
    vector <node> tr[N];
    int newnode(int id, int l, int r){
        int k = idx[id] ++;
        tr[id].push_back({});
        tr[id][k].l = l, tr[id][k].r = r;
        tr[id][k].ls = tr[id][k].rs = -1;
        tr[id][k].maxn = -1e9;
        return k;
    }
    void pushup(int k, int id){
        tr[id][k].maxn = -1e9;
        if(lson != -1) tr[id][k].maxn = max(tr[id][k].maxn, tr[id][lson].maxn);
        if(rson != -1) tr[id][k].maxn = max(tr[id][k].maxn, tr[id][rson].maxn);
    }
    void update(int k, int l, int x, int id){
        if(tr[id][k].l == tr[id][k].r){
            tr[id][k].maxn = x;
            return;
        }
        int mid = (tr[id][k].l + tr[id][k].r) >> 1;
        if(l <= mid){
            if(lson == -1){
                int t = newnode(id, tr[id][k].l, mid);
                lson = t;
            }
            update(lson, l, x, id);
        }
        else{
            if(rson == -1){
                int t = newnode(id, mid + 1, tr[id][k].r);
                rson = t;
            }
            update(rson, l, x, id);
        }
        pushup(k, id);
    }
    int query(int k, int l, int r, int id){
        if(l <= tr[id][k].l && tr[id][k].r <= r){
            return tr[id][k].maxn;
        }
        int mid = (tr[id][k].l + tr[id][k].r) >> 1;
        int ans = 0;
        if(l <= mid){
            if(lson != -1) ans = max(ans, query(lson, l, r, id));
        }
        if(mid < r){
            if(rson != -1) ans = max(ans, query(rson, l, r, id));
        }
        return ans;
    }
}T;

int solve(int fi, int se, int th){
    for(int i = 1; i <= n; i ++) pos[i].clear();
    for(int i = 1; i <= n; i ++){
        a[i] = pre[i][fi] - pre[i][se];
        b[i] = pre[i][fi] - pre[i][th];
        ori[i] = aa[i] = a[i];
    }
    sort(aa + 1, aa + 1 + n);
    for(int i = 1; i <= n; i ++){
        a[i] = lower_bound(aa + 1, aa + 1 + n, a[i]) - aa;
        pos[a[i]].push_back({b[i], i});
    }
    for(int i = 1; i <= n; i ++){
        T.idx[i] = 0; T.tr[i].clear();
        sort(pos[i].begin(), pos[i].end());
        if(pos[i].size()) T.newnode(i, 1, pos[i].size());
        for(int j = 0; j < pos[i].size(); j ++) T.update(0, j + 1, pos[i][j].second, i);
    }

    int ans = 0;
    for(int i = 1; i <= n; i ++){
        int ta = ori[i - 1] + k;
        ta = lower_bound(aa + 1, aa + 1 + n, ta) - aa;
        if(aa[ta] != ori[i - 1] + k) continue;
        int L = b[i - 1], R = b[i - 1] + k;
        int l = lower_bound(pos[ta].begin(), pos[ta].end(), (pii){L, 0}) - pos[ta].begin();
        int r = upper_bound(pos[ta].begin(), pos[ta].end(), (pii){R, 1e9}) - pos[ta].begin() - 1;
        if(l > r) continue;
        int tr = T.query(0, l + 1, r + 1, ta);
        ans = max(ans, tr - i + 1);
    }
    return ans;
}


int main(){
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);

    cin >>n>>k;
    for(int i = 1; i <= n; i ++){
        cin >>c[i];
        pre[i][1] = pre[i - 1][1];
        pre[i][2] = pre[i - 1][2];
        pre[i][3] = pre[i - 1][3];
        pre[i][c[i]] ++;
    }
    if(max({pre[n][1], pre[n][2], pre[n][3]}) - min({pre[n][1], pre[n][2], pre[n][3]}) <= k){
        cout <<n;
        return 0;
    }

    int ans = 0;
    for(int maxn = 1; maxn <= 3; maxn ++){
        for(int minn = 1; minn <= 3; minn ++){
            if(maxn == minn) continue;
            int sec = 6 - minn - maxn;
            ans = max(solve(maxn, sec, minn), ans);
        }
    }
    cout <<ans;

    return 0;
}
```

:::
