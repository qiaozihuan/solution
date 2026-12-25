## P17586 【LABOI-R1】冒险游戏 / game题解

呃这题是因为心情不好被谷友推荐来写这题放松一下的，确实适合作为放松的好题。可惜没参加成比赛。


做题过程非常顺利，思路顺着题目想就行。

首先考虑从一个点出发，直到出了边界后，走的一定是连续的一段。证明很简单，假设最后走完的路程中有空着的，那么走的过程中在向左或向右找到第一个没走过的位置时一定会找到它，与假设矛盾。

因为一定会出边界，所以走完的路程一定是区间的前缀或后缀，前后缀分开计数即可。记 $cnt_{0}(l, r)$ 为区间 $[l, r]$ 中 $0$ 的个数。考虑前缀 $[l, i]$，如果它走的路程是这个前缀，那么从某个点出发，向左的次数一定是区间内 $0$ 的个数，因为只有 $0$ 会向左贡献 $1$ 的距离。于是可以得到出发点为 $l + cnt_{0}(l, i) - 1$ 时将 $[l, i]$ 走遍并从左端出去。

 对于每个前缀，如果 $cnt_{0}$ 相同则出发点相同，只计数一次，记所以该区间前缀贡献为：
 $$\sum_{i \in [l, r] \land a_i = 0}[cnt_{0}(l, i) - (l - 1)] \\
 = \sum_{i \in [l, r] \land a_i = 0}i - cnt_{0}(l, r) \times (l - 1)$$

 开一个线段树维护所有 $0$ 的位置和以及个数即可。后缀同理。

 ```cpp
#include <bits/stdc++.h>
#define int long long
#define inf 1e9
#define ios ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
using namespace std;
// #define MULTITEST
// #define TIMING
// #define AC
// #define TESTING
const int N = 1e6 + 5;
int n, q, a[N];
struct node{
    int sump0, sump1;
    int cnt0, cnt1;
};
node tr[N << 2];
bool tag[N << 2];
node merge(node a, node b){
    node res;
    res.sump0 = a.sump0 + b.sump0;
    res.sump1 = a.sump1 + b.sump1;
    res.cnt0 = a.cnt0 + b.cnt0;
    res.cnt1 = a.cnt1 +  b.cnt1;
    return res;
}
void push_down(int o){
    if(tag[o] == false)return ;
    int ls = o << 1, rs = ls | 1;
    tag[ls] ^= 1; tag[rs] ^= 1;
    swap(tr[ls].sump0, tr[ls].sump1); swap(tr[rs].sump0, tr[rs].sump1);
    swap(tr[ls].cnt0, tr[ls].cnt1); swap(tr[rs].cnt0, tr[rs].cnt1);
    tag[o] = false;
}
void build(int o, int l, int r){
    if(l == r){
        if(a[l] == 0)tr[o] = {l, 0, 1, 0};
        else tr[o] = {0, l, 0, 1};
        tag[o] = false;
        return ;
    }
    int mid = (l + r) >> 1, ls = o << 1, rs = ls | 1;
    build(ls, l, mid);
    build(rs, mid + 1, r);
    tr[o] = merge(tr[ls], tr[rs]);
}
void update(int o, int l, int r, int L, int R){
    if(L <= l && r <= R){
        swap(tr[o].sump0, tr[o].sump1);
        swap(tr[o].cnt0, tr[o].cnt1);
        tag[o] ^= 1;
        return ;
    }
    push_down(o);
    int mid = (l + r) >> 1, ls = o << 1, rs = ls | 1;
    if(L <= mid)update(ls, l, mid, L, R);
    if(R > mid)update(rs, mid + 1, r, L, R);
    tr[o] = merge(tr[ls], tr[rs]);
}
node query(int o, int l, int r, int L, int R){
    if(L <= l && r <= R){
        return tr[o];
    }
    push_down(o);
    int mid = (l + r) >> 1, ls = o << 1, rs = ls | 1;
    if(R <= mid)return query(ls, l, mid, L, R);
    if(L > mid)return query(rs, mid + 1, r, L, R);
    return merge(query(ls, l, mid, L, R), query(rs, mid + 1, r, L, R));
}
void _std(){
    cin >> n >> q;
    for(int i = 1;i <= n;i ++){
        cin >> a[i];
    }
    build(1, 1, n);
    for(int i = 1;i <= q;i ++){
        int op, l, r; cin >> op >> l >> r;
        if(op == 1){
            update(1, 1, n, l, r);
        }else{
            node res = query(1, 1, n, l, r); 
            int lp = res.sump0 - res.cnt0 * (l - 1);
            int rp = res.cnt1 * (r + 1) - res.sump1;
            cout << lp + rp << "\n";
        }
    }
}

/*

*/
// g++ sol.cpp -o sol.exe -O2 -std=c++23 -Wl,--stack=536870912
#ifdef TIMING
using namespace std::chrono;
#endif
signed main(){
    ios;
#ifdef TIMING
    auto start = steady_clock::now();
#endif
#ifdef AC
	freopen("xxx.in", "r", stdin);
	freopen("xxx.out", "w", stdout);
#endif
#ifdef TESTING
    freopen("sol.out", "w", stdout);
    freopen("data.in", "r", stdin);
#endif
	int T = 1;
#ifdef MULTITEST	
	cin >> T;
#endif
    while(T --){
    	_std();
    }
#ifdef TIMING
    auto end = steady_clock::now();
    auto dur = duration_cast<milliseconds>(end - start).count();
    cout << dur << "\n";
#endif
    return 0;
}
```
