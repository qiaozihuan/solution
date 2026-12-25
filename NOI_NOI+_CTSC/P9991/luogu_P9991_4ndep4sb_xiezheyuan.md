## 思路

重量级扫描线好题。

首先我们需要考虑可能的答案区间是怎样的，经过一段时间的画图思考，可以发现有三种。

第一种：左部半出台（注：本文的表格形示意图中，$A$ 与 $B$ 表示两个相邻两个相同的字符，$L$ 与 $R$ 表示可能得一个询问区间，省略号表示省略掉一些字符，问号表示这个字符不重要，X 表示一个字符）：

| $A$ | ... | $L$ | ... | $B$ | ... | $R$ |
| :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| X | ... | ? | ... | X | ... | ? |

则 $[L,B)$ 是 $[L,R]$ 的一个可能答案。

第二种：右部半出台：

| $L$ | ... | $A$ | ... | $R$ | ... | $B$ |
| :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| ? | ... | X | ... | ? | ... | X |

则 $(A,R]$ 是 $[L,R]$ 的一个可能答案。

第三种：被包含的“短球”：

| $L$ | ... | $A$ | ... | $B$ | ... | $R$ |
| :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| ? | ... | X | ... | X | ... | ? |

则 $(L,B)$ 是 $[L,R]$ 的一个可能答案。

我们可以分别求出这三种情况下的答案，最后取最大值。而这三个问题都是可以扫描线的。

比如说第一种情况，我们可以把所有询问都挂在左端点上，然后对于询问，查询线段树区间最大值，然后把后继插入到线段树上，把这个点删掉。后面几种情况同理。

注意这道题可能有较多的细节，务必想好如何实现后再着手写代码。

时间复杂度 $O(m\log n)$。

## 代码

需要 C++ 11 和 O2：

```cpp
#include <bits/stdc++.h>
#define ls (i << 1)
#define rs (i << 1 | 1)
#define mid ((l + r) >> 1)
// #define int long long
#define getchar getchar_unlocked
#define putchar putchar_unlocked
#define rint register int
using namespace std;

const int N = 2e6 + 5;
int n, m, a[N], last[N], nxt[N], pre[N];

template<class T>
inline void read(T& x){
	x=0; rint f=1; char ch = getchar();
	while(ch<'0'||ch>'9') {if (ch=='-') f=-1; ch=getchar();}
	while(ch>='0'&&ch<='9') {x=x*10+ch-48; ch=getchar();}
	x = x*f;
}
template<class T>
void write(T x){
    static int sta[65];
    int top = 0;
    do {sta[top++] = x % 10; x /= 10; } while(x);
    while(top) putchar(sta[--top] + 48);
}

struct sgt{
    int t[N << 2];

    void build(int i, int l, int r){
        t[i] = INT_MIN;
        if(l == r) return;
        return build(ls, l, mid), build(rs, mid + 1, r);
    }

    void update(int p, int v, int i, int l, int r){
        if(l == r) return t[i] = v, void();
        if(p <= mid) update(p, v, ls, l, mid);
        else update(p, v, rs, mid + 1, r);
        t[i] = max(t[ls], t[rs]);
    }

    int query(int ql, int qr, int i, int l, int r){
        if(ql <= l && r <= qr) return t[i];
        int ans = INT_MIN;
        if(ql <= mid) ans = max(ans, query(ql, qr, ls, l, mid));
        if(mid < qr) ans = max(ans, query(ql, qr, rs, mid + 1, r));
        return ans;
    }
} sgt1;

vector<pair<int,int> > qul[N], qur[N];
int answer[N];

void solve1(){
    for(int i=1;i<=n;i++){
        if(!pre[i]){
            sgt1.update(i, i, 1, 1, n);
        }
    }
    for(int i=1;i<=n;i++){
        for(auto& [r, id] : qul[i]){
            if(i == r) continue;
            answer[id] = max(answer[id], sgt1.query(i, r, 1, 1, n) - i);
        }
        if(nxt[i]) sgt1.update(nxt[i], nxt[i], 1, 1, n);
        sgt1.update(i, INT_MIN, 1, 1, n);
    }
}

void solve2(){
    for(int i=1;i<=n;i++){
        if(!nxt[i]) sgt1.update(i, -i, 1, 1, n);
    }
    for(int i=n;i>=1;i--){
        for(auto& [l, id] : qur[i]){
            if(i == l) continue;
            answer[id] = max(answer[id], sgt1.query(l, i, 1, 1, n) + i);
        }
        if(pre[i]) sgt1.update(pre[i], -pre[i], 1, 1, n);
        sgt1.update(i, INT_MIN, 1, 1, n);
    }
}

void solve3(){
    for(int i=1;i<=n;i++){
        if(pre[i]) sgt1.update(pre[i], i - pre[i] - 1, 1, 1, n);
        for(auto& [l, id] : qur[i]){
            answer[id] = max(answer[id], sgt1.query(l, i, 1, 1, n));
        }
    }
}

signed main(){
    read(n); read(m);
    for(int i=1;i<=n;i++){
        read(a[i]);
        pre[i] = last[a[i]];
        nxt[pre[i]] = i;
        last[a[i]] = i;
    }
    for(int i=1;i<=m;i++){
        int l, r; read(l); read(r);
        qul[l].push_back({r, i});
        qur[r].push_back({l, i});
        // if(i == 79) cerr << l << ' ' << r << '\n';
    }
    sgt1.build(1, 1, n);
    solve1();
    sgt1.build(1, 1, n);
    solve2();
    sgt1.build(1, 1, n);
    solve3();
    for(int i=1;i<=m;i++) write(answer[i]), putchar('\n');
    return 0;
}

// Written by xiezheyuan
```

## 数据生成器

提供一个简易数据生成器，可以帮助验证正确性。将 `2e6` 改为其他数字可以调整生成数据的规模：

```python
import random

file = open("P9991.in", "w")
n = int(2e6)
m = int(2e6)

a = [random.randint(1, n) for _ in range(n)]
print(n, m, file=file)
print(*a, file=file)

for i in range(m):
    l = random.randint(1, n)
    r = random.randint(1, n)
    if l > r:
        l, r = r, l
    print(l, r, file=file)
file.close()
```
