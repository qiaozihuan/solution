模拟赛场紫了，感动哭了。

### 思路

你注意到，询问的区间和变换的轮次的相对独立的，设一个元素 $i$ 在第 $z_i$ 轮被删除，其左侧相邻元素为 $x_i$，右侧为 $y_i$。

由于每个元素的 $x_i,y_i,z_i$ 的取值是不受询问区间影响，故考虑将其直接求出，拿双向链表模拟即可，永远不会被删除的元素可以直接不管。

考虑求出每次询问的区间内被删除的元素个数，不难发现就是在问 $l\le x_i\land r\ge y_i\land t\ge z_i$ 的元素个数，跑 CDQ 分治进行三维数点即可。每次询问的答案就是区间长度减去被删除的元素个数。

$n,q$ 同阶，时间复杂度为 $O(n\log^2 n)$。

### 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 2e5 + 5 , inf = 0x3f3f3f3f;
int n , q , a[N] , ls[N] , rs[N] , vis[N] , ans[N] , BIT[N] , vt , t , tot;
struct QRY {
    int l , r , t;
}b[N];
queue<int>que;
void erase(int x) {
    rs[ls[x]] = rs[x] , ls[rs[x]] = ls[x];
}
struct Node {
    int x , y , z , id;
}A[N * 2] , B[N * 2];
bool cmp(Node x , Node y) {
    if(x.z == y.z) return (x.id == -1) > (y.id == -1);
    return x.z < y.z;
}
inline void add(int i , int v) {
    for(; i <= n ; i += i & -i) {
        if(vis[i] != vt) {
            vis[i] = vt;
            BIT[i] = 0;
        }
        BIT[i] += v;
    }
}
inline int sum(int i) {
    int h = 0;
    for(; i ; i -= i & -i) {
        if(vis[i] != vt) continue;
        h += BIT[i];
    }
    return h;
}
void CDQ(int l , int r) {
    if(l == r) return;
    int mid = (l + r) >> 1;
    CDQ(l , mid) , CDQ(mid + 1 , r) , vt ++;
    int i = l , j = mid + 1 , k = l;
    while(i <= mid && j <= r) {
    if(A[i].x >= A[j].x) {
        if(A[i].id == -1) add(A[i].y , 1);
        B[k] = A[i] , k ++ , i ++;
    } else {
        if(A[j].id != -1) ans[A[j].id] += sum(A[j].y);
        B[k] = A[j] , k ++ , j ++;
    }
    }
    while(i <= mid) B[k] = A[i] , k ++ , i ++;
    while(j <= r) {
        if(A[j].id != -1) ans[A[j].id] += sum(A[j].y);
        B[k] = A[j] , k ++ , j ++;
    }
    for(i = l ; i <= r ; i ++) A[i] = B[i];
}
int main() {
    ios::sync_with_stdio(0) , cin.tie(0) , cout.tie(0);
    cin >> n >> q;
    for(int i = 1 ; i <= n ; i ++) cin >> a[i];
    for(int i = 1 ; i <= q ; i ++) cin >> b[i].l >> b[i].r >> b[i].t;
    for(int i = 1 ; i <= n ; i ++) ls[i] = i - 1 , rs[i] = i + 1;
    rs[0] = 1 , ls[n + 1] = n;
    for(int i = 2 ; i < n ; i ++) if(a[i - 1] > a[i] && a[i] < a[i + 1]) que.push(i) , vis[i] = 1;
    while(1) {
        vt ++ , t ++;
        vector<int>now;
        while(!que.empty()) {
            int u = que.front();
            A[++ tot] = {ls[u] , rs[u] , t , -1};
            if(vis[ls[u]] != vt) vis[ls[u]] = vt , now.emplace_back(ls[u]);
            if(vis[rs[u]] != vt) vis[rs[u]] = vt , now.emplace_back(rs[u]);
            que.pop();
            erase(u);
        }
        for(auto v : now) {
            if(ls[v] != 0 && rs[v] != n + 1 && a[ls[v]] > a[v] && a[v] < a[rs[v]]) que.push(v);
        }
        if(que.empty()) break;
    }
    for(int i = 1 ; i <= q ; i ++) A[++ tot] = {b[i].l , b[i].r , b[i].t , i};
    sort(A + 1 , A + tot + 1 , cmp) , CDQ(1 , tot);
    for(int i = 1 ; i <= q ; i ++) cout << b[i].r - b[i].l + 1 - ans[i] << '\n';
    return 0; 
}
```
