### 思路
最少要多少，显然二分。

考虑 check。不难发现没有限制的人取剩下的。考虑要求美味度大的，我们先考虑限制较为紧张的，所以按要求从大到小排序。然后对于每个人，我们发现他每次肯定会在他能选的所有菜里面选最贵的那一个，因为这个最难被对价钱有要求的人取到，因此我们可以在拿指针扫这个人能选的菜的同时用堆维护最大的取掉。然后考虑对价格有限制的人，我们按他们的限制从小到大排序，能取就取即可。

### 代码
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;

const int N = 5e4 + 5, M = 2e5 + 5;

int n, m, p, q, a[N], b[N], tot, len;

struct Node {
    int a, b;
} dish[M], c[M], d[M];

__inline__ bool cmpa(Node x1, Node x2) {
    return x1.a > x2.a;
}

__inline__ bool cmpb(Node x1, Node x2) {
    return x1.b < x2.b;
}

__inline__ bool cmp1(int x1, int x2) {
    return x1 > x2;
}

__inline__ bool cmp2(int x1, int x2) {
    return x1 < x2;
}

__inline__ void work(int x) {
    if(x != 1 && c[x].b > c[x / 2].b) {
        swap(c[x], c[x / 2]);
        work(x / 2); 
    }
}

__inline__ void work1(int x) {
    if(x * 2 + 1 <= tot && c[x * 2 + 1].b >= c[x].b && c[x * 2 + 1].b >= c[x * 2].b) {
        swap(c[x * 2 + 1], c[x]);
        work1(x * 2 + 1);
    }
    else if(x * 2 <= tot && c[x * 2].b >= c[x].b) {
        swap(c[x], c[x * 2]);
        work1(x * 2);
    }
}

__inline__ bool check(int x) {
    if((n - p - q) * x >= m) {
        return 1;
    }
    
    tot = len = 0;
    int tmp = 1;
    
    for(int i = 1; i <= p; i ++) {
        while(tmp <= m && dish[tmp].a >= a[i]) {
            c[++ tot] = {dish[tmp].a, dish[tmp].b};
            work(tot);
            tmp ++;
        }// 把这个人能取的全部丢进去
        
        for(int j = 1; j <= x; j ++) {
            if(tot) {// 取最大的
                swap(c[1], c[tot]);
                tot --;
                work1(1);
            }
            else {
                break;
            }
        }
    }
    
    for(int i = 1; i <= tot; i ++) {
        d[++ len] = c[i];
    }
    
    for(int i = tmp; i <= m; i ++) {
        d[++ len] = dish[i];
    }
    
    sort(d + 1, d + len + 1, cmpb);
    
    tmp = 1;
    
    for(int i = 1; i <= q; i ++) {
        for(int j = 1; j <= x; j ++) {
            if(tmp <= len && b[i] >= d[tmp].b) {
                tmp ++;
            }// 能取就取
            else {
                break;
            }
        }
    }
    
    if(len - tmp + 1 <= (n - p - q) * x) {
        return 1;
    }// 最后没限制的人取剩下的
    
    return 0;
}

signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0), cout.tie(0);
    
    cin >> n >> m >> p >> q;
    
    if(m == 0) {
        cout << 0;
        return 0;
    }
    
    for(int i = 1; i <= m; i ++) {
        cin >> dish[i].a >> dish[i].b;
    }    
    
    sort(dish + 1, dish + m + 1, cmpa);
    
    for(int i = 1; i <= p; i ++) {
        cin >> a[i];
    }
    
    sort(a + 1, a + p + 1, cmp1);
    
    for(int i = 1; i <= q; i ++) {
        cin >> b[i];
    }
    
    sort(b + 1, b + q + 1, cmp2);
    
    int l = 1, r = m, ans = -1;
    
    while(l <= r) {
        int mid = (l + r) >> 1;
        
        if(check(mid)) {
            ans = mid;
            r = mid - 1;
        }
        else {
            l = mid + 1;
        }
    }
    
    cout << ans;
    
    return 0;
}
```
