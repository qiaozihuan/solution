# P14089 [ICPC 2023 Seoul R] K-Lottery
[P14089 [ICPC 2023 Seoul R] K-Lottery](https://www.luogu.com.cn/problem/P14089)

## 思路

看到是类似子串匹配的东西，我们想哈希。因为给出的模式串是一个排列，所以我们考虑将目标串也转换为一个排列。

一个比较暴力的思路是：挨个尝试所有目标串中的子串，然后对目标串进行排序，离散化，也得到一个排列，接着计算这个序列的哈希值，与模式串进行比对。

## 优化

上述方法显然过于暴力，需要进行优化。我们发现上述操作类似于一个滑动窗口，考虑是否能够从上一个窗口的结果继承过来。

这时，可能会想到一个假思路：用任意一个数据结构维护第 $k$ 大，然后加元素时就加入其对哈希值的贡献，这里哈希值的幂次通过数据结构维护。但是这样显然是错的，因为一个数的排名是不断在变化的，加入一个数后，其他数的排名也有可能发生变化，最坏情况下需要移动所有数的排名，复杂度退化。

我们需要一种维护方式，使其能在较小的复杂度从上一个窗口继承过来所有窗口内数字的排名。

### 逆排列

给出一个不是很形式化的定义：对于一个排列 $p$，其逆排列为一个排列 $a$，当且仅当 $\forall i \in \{1,2,3,...,n\}, a_{p_i} = i$。直观来说，逆排列的第 $i$ 项就是原排列中 $i$ 这个元素在的位置。

如何使用逆排列来降低复杂度？考虑先计算出模式串的所有逆排列，接着算出哈希值，用来为之后的比对做准备。如何维护当前窗口内所有元素的逆排列的哈希值？权值线段树。我们将当前元素 $i$ 放到 $i$ 的位置上，然后呢？值要存什么？我们发现权值线段树的维护方式和逆排列很像，都是将元素 $i$ 放到 $i$ 的位置上。我们想维护逆排列，发现逆排列中 $i$ 这个位置存的是原排列中 $i$ 所在的位置，那我们也尝试在权值线段树里存 $i$ 在原排列中的位置。如何存呢？可以用一种类似时间戳的东西，每次将元素插入权值线段树，值是 $K$，每次移动窗口时就将所有值减 $1$，这样得到的恰好是原排列中每个元素所在的位置。然后每个节点上顺便维护一个区间哈希值就做完了。

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef unsigned long long ull;
const ull BASE = 23333;
vector<ull> preb;
vector<ull> sumb;

struct Tag{
    int add = 0;
    bool del = 0;
    bool ins = 0;
    Tag operator+(const Tag &x)const{
        return {add + x.add,del || x.del,ins || x.ins};
    }
};

struct Node{
    ull ha;
    int cnt = 0;
    int lth = 1;
    Node operator+(const Node &x)const{
        return {ha * preb[x.cnt] + x.ha,cnt + x.cnt,lth + x.lth};
    }
    void apply(const Tag &x){
        if(x.ins){
            cnt = lth;
        }
        ha += x.add * sumb[cnt];
        if(x.del){
            ha = 0;
            cnt = 0;
        }
    }
};

struct Segment_tree{
    int n;
    vector<Node> nodes;
    vector<Tag> tags;

    Segment_tree(const vector<Node> &arr){
        n = arr.size() - 1;
        nodes.resize(n * 4);
        tags.resize(n * 4);
        build(1,1,n,arr);
    }
    Segment_tree(const int &maxn){
        n = maxn;
        nodes.resize(n * 4);
        tags.resize(n * 4);
    }

    void pushup(int p){
        nodes[p] = nodes[p<<1] + nodes[p<<1|1];
    }
    void apply(int p,const Tag &x){
        nodes[p].apply(x);
        tags[p] = tags[p] + x;
    }
    void pushdown(int p){
        apply(p<<1,tags[p]);
        apply(p<<1|1,tags[p]);
        tags[p] = Tag();
    }

    void build(int p,int l,int r,const vector<Node> &a){
        if(l == r){
            nodes[p] = a[l];
            return;
        }
        int mid = (l + r) >> 1;
        build(p<<1,l,mid,a);
        build(p<<1|1,mid + 1,r,a);
        pushup(p);
    }
    void update(int p,int l,int r,int d,int b,const Tag &x){
        if(l >= d && r <= b){
            apply(p,x);
            return;
        }
        pushdown(p);
        int mid = (l + r) >> 1;
        if(mid >= d) update(p<<1,l,mid,d,b,x);
        if(mid < b) update(p<<1|1,mid + 1,r,d,b,x);
        pushup(p);
    }
    Node query(int p,int l,int r,int d,int b){
        if(l >= d && r <= b){
            return nodes[p];
        }
        pushdown(p);
        int mid = (l + r) >> 1;
        if(mid >= b) return query(p<<1,l,mid,d,b);
        if(mid < d) return query(p<<1|1,mid + 1,r,d,b);
        return query(p<<1,l,mid,d,b) + query(p<<1|1,mid + 1,r,d,b);
    }
};

int main(){
    int k,m,n;
    cin>>k>>m>>n;
    unordered_map<ull,int> mp;
    vector<vector<int>> tic(m + 1,vector<int>(k + 1));
    for(int i = 1;i <= m;i++){
        for(int j = 1;j <= k;j++){
            cin>>tic[i][j];
        }
    }
    for(int i = 1;i <= m;i++){
        vector<int> tmp(k + 1);
        for(int j = 1;j <= k;j++){
            tmp[tic[i][j]] = j;
        }
        ull ha = 0;
        for(int j = 1;j <= k;j++){
            ha = ha * BASE + tmp[j];
        }
        mp[ha] = i;
    }
    preb.resize(n + 1);
    sumb.resize(n + 1);
    preb[0] = 1;
    for(int i = 1;i <= n;i++){
        preb[i] = preb[i-1] * BASE;
        sumb[i] = sumb[i-1] + preb[i-1];
    }
    vector<int> a(n + 1);
    for(int i = 1;i <= n;i++){
        cin>>a[i];
    }
    auto disc = a;
    disc[0] = INT_MIN;
    sort(disc.begin(),disc.end());
    disc.erase(unique(disc.begin(),disc.end()),disc.end());
    auto idx = [&](int x) -> int {
        return lower_bound(disc.begin(),disc.end(),x) - disc.begin();
    };
    Segment_tree t(n);
    for(int i = 1;i <= k - 1;i++){
        if(i != 1) t.update(1,1,n,1,n,{-1,0,0});
        t.update(1,1,n,idx(a[i]),idx(a[i]),{k,0,1});
    }
    for(int i = k;i <= n;i++){
        t.update(1,1,n,1,n,{-1,0,0});
        t.update(1,1,n,idx(a[i]),idx(a[i]),{k,0,1});
        if(mp.count(t.query(1,1,n,1,n).ha)){
            int id = mp[t.query(1,1,n,1,n).ha];
            for(int j = 1;j <= k;j++){
                cout<<tic[id][j]<<' ';
            }
            return 0;
        }
        t.update(1,1,n,idx(a[i-k+1]),idx(a[i-k+1]),{-1,1,0});
    }
    cout<<0;
    return 0;
}
```
