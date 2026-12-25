首先，对于一个数字 $n$，它的二进制位数是 $\lfloor \log_2 n\rfloor + 1$，为了方便阅读，下文用 $\log n$ 代替。

我们每次删除的都是 $1\sim n$ 的二进制串，因此它的长度应该小于等于 $\log n$，所以我们对于原串 $s$ 的每位 $i$ 都向后 $\log n$ 个字符都扫描一遍，假设获得到的数字是 $v$，那么就添加一个 $v\to i$ 的映射关系。

删除的时候就在这个位置的前 $\log n$，后 $\log v$ 都更新一下。这样更新的原因是后 $\log v$ 个元素是被删除掉的，所以需要删掉对应的映射关系；前 $\log n$ 个向后关系有所改变，所以需要重新更新。

考虑如何处理坐标的变化，肯定是不能在映射里面修改的，这样复杂度太大了，所以用记录偏移量的方式，每次删除相当于在一个位置的后面的真实坐标都要减去 $\log v$，所以这里开一个树状数组就可以了。

然后考虑这个映射关系如何维护，由于 $v$ 于 $n$ 数量级相同，所以可以直接开数组，然后这个数组内需要一个支持动态 `add,delete,min,size` 的数据结构，所以用可删堆来实现，相较于 `std::set` 常数要小一些。

删除之后再次访问的时候需要跳过删除掉的地方，这个操作可以用链表实现。由于更新的时候需要向前走，所以是双链表。

复杂度分析：删除的时候每次更新 $O(\log n)$ 个元素，每次更新的复杂度是 $O(\log^2 n)$，所以删除的复杂度是 $O(\log^3 n)$。

但是一共只会执行 $O(\frac{n}{\log n})$ 次删除，所以最终的复杂度是 $O(n\log^2 n)$。

代码比较丑陋，轻喷/kel

```cpp
#include <bits/stdc++.h>
using namespace std;

#define lowbit(x) ((x)&(-x))
const int N = 1200010;

struct RemovableHeap {
    priority_queue<int, vector<int>, greater<int>> v, d;
    void remove(int x) {
        d.push(x);
    }

    int top() {
        while (d.size() && v.top() == d.top()) v.pop(), d.pop();
        return v.top();
    }

    void push(int x) {
        v.push(x);
    }

    int size() {
        return v.size() - d.size();
    }
} heap[N];

int n, a[N], lg2[N], nxt[N], pre[N], lg2n;

struct BIT {
    int tr[N];

    int query(int p) {
        int res = 0;
        for (; p; p -= lowbit(p)) res += tr[p];
        return res;
    }

    void add(int p, int k) {
        for (; p < N; p += lowbit(p)) tr[p] += k;
    }
} bit;

void update(int s, bool add = true) {
    if (a[s] == 0) return;

    for (int i = s, now = 0, cnt = 0; i && cnt < lg2n; i = nxt[i], cnt++) {
        now = now << 1 | a[i];
        if (add) heap[now].push(s);
        else heap[now].remove(s);
    }
}

void remove(int s, int bits) {
    int ne = s, raws = s;
    bit.add(s, -bits);
    for (int i = 0; i < bits; i++) {
        update(ne, false);
        ne = nxt[ne];
    }

    pre[ne] = pre[s];
    for (int i = 0; s && i < lg2n; i++) {
        s = pre[s];
        update(s, false);
    }
    s = raws;
    if (pre[s]) nxt[pre[s]] = ne;
    for (int i = 0; s && i < lg2n; i++) {
        s = pre[s];
        update(s);
    }
}

int main() {
    static char s[N];
    scanf("%d%s", &n, s+1);
    for (int i = 1; i <= n; i++) a[i] = s[i] ^ 48;
    // lg2[i] 表示 floor(log2(i)) + 1
    lg2[1] = 0;
    for (int i = 2; i <= n; i++) lg2[i] = lg2[i>>1] + 1;

    for (int i = 1; i <= n; i++) lg2[i]++, nxt[i] = i+1, pre[i] = i-1;
    nxt[n] = 0, lg2n = lg2[n];

    for (int i = 1; i <= n; i++) update(i);
    for (int i = 1; i <= n; i++) {
        if (heap[i].size() == 0) puts("-1 0");
        else {
            int p = heap[i].top(), sz = heap[i].size();
            printf("%d %d\n", p + bit.query(p), sz);
            remove(p, lg2[i]);
        }
    }

    return 0;
}
```
