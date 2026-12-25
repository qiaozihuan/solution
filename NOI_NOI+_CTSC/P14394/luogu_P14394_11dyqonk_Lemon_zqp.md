### 简化题意
本题给定 $n$ 个二元组 $(r_i,h_i)$，每次询问保留 $r_i\ge A$ 且 $h_i\le B$ 的点，要求将这些点划分为最少的严格上升子序列。

### 思路
根据 Dilworth 定理，最少严格上升子序列划分数等价于对应点集中最长非严格下降子序列的长度，这也是我们需要求解的答案。

首先对高度 $h$ 进行离散化处理，压缩其值域以适配树状数组，接着对套娃按半径升序、同半径高度降序排序，倒序遍历并使用树状数组维护前缀最大值，求出每个套娃对应的最长非严格下降子序列长度 $dp_i$。

之后将所有套娃和询问合并，按半径降序排序，同半径时优先处理套娃再处理询问，保证遍历过程中已加入的点均满足 $r$ 大于等于当前询问的 $A$，最后顺序遍历合并后的序列，遇到套娃就将其 $dp$ 值插入树状数组，遇到询问则查询高度不大于对应值的前缀最大 $dp$ 值，该值即为当前询问的答案，最终按询问顺序输出结果即可。

### 代码
```
#include<bits/stdc++.h>
const int N = 1e6 + 5;
typedef long long ll;
using namespace std;

int n, q;
int ans[N], tr[N];
vector<int> ls;

struct node{
    int r, h, id, dp;
} e[N], qry[N];

int lowbit(int x){
    return x & -x;
}

void update(int x, int k){
    for(int i = x; i <= ls.size(); i += lowbit(i)){
        tr[i] = max(tr[i], k);
    }
}

int query(int x){
    int ans = 0;
    for(int i = x; i >= 1; i -= lowbit(i)){
        ans = max(ans, tr[i]);
    }
    return ans;
}

int find(int x){
    return lower_bound(ls.begin(), ls.end(), x) - ls.begin() + 1;
}

bool cmp1(node a, node b){
    if(a.r != b.r) return a.r < b.r;
    return a.h > b.h;
}

bool cmp2(node a, node b){
    if(a.r != b.r) return a.r > b.r;
    return a.id < b.id;
}

int main(){
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
    cin >> n >> q;
    for(int i = 1; i <= n; i++){
        cin >> e[i].r >> e[i].h;
        e[i].id = 0;
        ls.push_back(e[i].h);
    }
    for(int i = 1; i <= q; i++){
        cin >> qry[i].r >> qry[i].h;
        qry[i].id = i;
        ls.push_back(qry[i].h);
    }
    sort(ls.begin(), ls.end());
    ls.erase(unique(ls.begin(), ls.end()), ls.end());
    sort(e + 1, e + n + 1, cmp1);
    for(int i = n; i >= 1; i--){
        int p = find(e[i].h);
        e[i].dp = query(p) + 1;
        update(p, e[i].dp);
    }
    for(int i = 1; i <= q; i++){
        e[n + i] = qry[i];
    }
    sort(e + 1, e + n + q + 1, cmp2);
    memset(tr, 0, sizeof(tr));
    for(int i = 1; i <= n + q; i++){
        int p = find(e[i].h);
        if(!e[i].id) update(p, e[i].dp);
        else ans[e[i].id] = query(p);
    }
    for(int i = 1; i <= q; i++) cout << ans[i] << '\n';
    return 0;
}
```
