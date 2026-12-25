好题，使人大脑旋转。

-------------------

[P17666 [IO 2025 #3] 奈弗莫尔学院的事件](https://www.luogu.com.cn/problem/P17666)

算法使用：动态开点线段树，二分，堆。

看题，发现一次查询实际上包含两个东西。

1. 对居民的智力做一次变换。
2. 查询以固定点为中心的符合要求区间最小大小。

查询固定中心的最小大小让人自然联想到了二分。于是难点在考虑对居民智力如何快速做变换。

我们发现，对于每次查询都进行一次原地更新似乎不太现实，因为可以通过每次都查满来卡人，我们每次更新所有人无法少于 $\text{O}(n)$，于是总复杂度来到 $\text{O}(nq)$，炸完了。

不难注意到，变化是单调的，即智力一直下降，合作能力一直上升。发现题目没有要求强制在线，于是可以离线做。

我们特判掉每次智力下降的时候倍率为 $1$ 的情况，于是每个居民最多智力下降 $\log V$ 次，因为最后智力为 $0$ 后可以直接抛掉。

于是维护居民智力变换变为了 $$\text{O}(n \log V)$$，接下来考虑怎么求区间。

注意到求取区间所需数据：智力总和。又考虑到每个人的智力都会变化，自然想到树状数组或者线段树一类的东西。树状数组另一篇讲了，所以这个讲线段树。

发现区间特别大，同时没什么好的离散化的想法，干脆动态开点线段树。

于是，我们就得到了做法：
1. 离线维护居民智力变化。
2. 动态开点线段树维护区间智力总和。
3. 二分求取最小区间。

时间复杂度：$$\text{O}(q \log^2 V)$$

## 代码
```
#include<bits/stdc++.h>
#define int long long
#define endl '\n'
using namespace std;
const long long inf = 1e18;
const long long mod = 998244353;
const long long N = 1e5 + 5;
int n , m;
int pos[N] , x[N] , y[N];
int _div[N] , add[N];
struct who{
    int id , y;
    who(){}
    who(int _id , int _y){id = _id , y = _y;}
};
struct que{
    int id , y , pos , x;
}question[N];
struct cmp{
    bool operator() (who _x , who _y) const{
        return _x.y > _y.y;
    }
};
priority_queue<who , vector<who> , cmp>q;
int tot = 0;
struct segment_tree{
    struct node{
        int l , r;
        int v;
        node(){}
        node(int _v){v = _v;}
    }a[N << 5];
    int cnt = 1;
    inline void push_up(int u)
    {
        a[u].v = (a[u].l == 0 ? 0 : a[a[u].l].v) + (a[u].r == 0 ? 0 : a[a[u].r].v);
    }
    inline int new_node(int u , int dir)
    {
        if(dir == 0)
        {
            a[u].l = a[u].l == 0 ? ++cnt : a[u].l;
            return a[u].l;
        }
        else{
            a[u].r = a[u].r == 0 ? ++cnt : a[u].r;
            return a[u].r;
        }
    }
    inline void add(int u , int l , int r , int aim , int v)
    {
        if(l == r)
        {
            a[u].v += v;
            return ;
        }
        int mid = l + r >> 1;
        if(aim <= mid)add(new_node(u , 0) , l , mid , aim , v);
        else add(new_node(u , 1) , mid + 1 , r , aim , v);
        push_up(u);
    }
    inline int query(int u , int l , int r , int al , int ar)
    {
        if(al <= l && r <= ar)return a[u].v;
        int mid = l + r >> 1;
        int res = 0;
        if(a[u].l && al <= mid)res += query(a[u].l , l , mid , al , ar);
        if(a[u].r && mid < ar)res += query(a[u].r , mid + 1 , r , al , ar);
        return res;
    }
}T;
int ans[N];
inline bool cmp(que& xx , que& yy){return xx.y < yy.y;}
inline int check(int& pos , int& s)
{
    if(s > tot)return -1;
    int l = 0 , r = (int)1e9 , mid;
    while(l < r)
    {
        mid = l + r >> 1;
        if(T.query(1 , (int)0 , (int)1e9 , max(pos - mid , 0ll) , min(pos + mid , (int)1e9)) < s)l = mid + 1;
        else r = mid;
    }
    return l;
}
signed main()
{
    ios::sync_with_stdio(0);
    cin.tie(0) , cout.tie(0);
    cin >> n >> m;
    for(int i = 1 ; i <= n ; i++)cin >> pos[i];
    for(int i = 1 ; i <= n ; i++)cin >> x[i] , tot += x[i];
    for(int i = 1 ; i <= n ; i++)cin >> y[i];
    for(int i = 1 ; i <= n ; i++)cin >> _div[i];
    for(int i = 1 ; i <= n ; i++)cin >> add[i];
    for(int i = 1 ; i <= m ; i++)cin >> question[i].pos >> question[i].x >> question[i].y , question[i].id = i;
    sort(question + 1 , question + 1 + m , cmp);
    for(int i = 1 ; i <= n ; i++)
    {
        T.add(1 , (int)0 , (int)1e9 , pos[i] , x[i]);
        q.push(who(i , y[i]));
    }
    int id , yy , xx;
    for(int ___ = 1 ; ___ <= m ; ___++)
    {
        while(!q.empty() && q.top().y < question[___].y)
        {
            id = q.top().id , yy = q.top().y , xx = x[id];
            if(_div[id] == 1)yy = inf;
            while(yy < question[___].y && xx > 0)yy += add[id] , xx /= _div[id];
            T.add(1 , (int)0 , (int)1e9 , pos[id] , xx - x[id]) , tot += xx - x[id] , x[id] = xx;
            q.pop();
            if(xx != 0)q.push(who(id , yy));
        }
        ans[question[___].id] = check(question[___].pos , question[___].x);
    }
    for(int i = 1 ; i <= m ; i++)cout << ans[i] << endl;
    return 0;
}

```
