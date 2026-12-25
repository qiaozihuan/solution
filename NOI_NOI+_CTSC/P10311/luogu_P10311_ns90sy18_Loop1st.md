先将 $a_i$ 排序。

考虑令分式值为 $x$，那么化简得 $\sum\limits_{i=1}^n(a_i-x)b_i=0$。由于 $b_i$ 恒正，我们需要让 $a_i - x$ 有正有负，我们令 $x$ 为中位数，这样的好处是 $<x$ 的部分和 $>x$ 的部分尽量均匀，容易进行配对。令 $c_i = a_i - x$。

我们先考虑 $n$ 为奇数的情况，此时设 $n=2k+1$，则 $x = a_{k+1}$，$c_i$ 在 $i \in [1, k+1)$ 时为负，$i = k + 1$ 时为 $0$，$i\in (k+1,n]$ 时为正。

我们可以考虑让 $[1, k+1)$ 的部分和 $(k+1, n]$ 的部分配对，这是简单的，让 $b_i=|c_{n-i+1}|$ 即可，和显然为 $0$。由于 $a_i$ 互不相同，$|c_i|$ 至多出现 $2$ 次，符合条件。然后由于 $c_i < m$，只要让 $b_{k+1} = m$ 即可。所以 $n$ 为奇数一定有解。

然后考虑 $n$ 为偶数的情况。设 $n=2k$。

若 $a_{k+1}-a_k>1$，则我们可以直接取任意 $x\in(a_k,a_{k+1})$，按照奇数的方法配对构造即可。

若 $a_{k+1}-a_k=1$，我们考虑令 $x = a_k$ 或 $x = a_{k+1}$。

当 $x = a_k$ 时，我们有 $c_{k+1}=1$，考虑在 $[1,k)$ 中选一个 $i$，让 $c_{k+1}$ 和 $c_n$ 都和 $c_i$ 配对，令 $c_n \gets c_n+1$，即 $b_{k+1}=b_n=|c_i|,b_i=c_n$。但是这要求 $|c_i|$ 不能出现在 $c_j, j \in (k+1, n]$ 中，否则会出现三次 $c_i$。如果存在 $c_i$ 我们可以构造，否则说明 $\{|c_1|,|c_2|,\dots,|c_{k-1}|\}$ 和 $\{c_{k+2},c_{k+3},\dots,c_n\}$ 完全相等。那么令 $x = a_{k+1}$，此时我们有 $c_k=-1$，可以令 $c_k$ 和 $c_1$ 一起匹配，令 $c_1\gets c_1-1$，相较于 $x = a_k$ 时的 $c_i$，现在两边的集合分别为 $\{|c_1-1|+1,|c_2|+1,\dots,|c_{k-1}|+1\}$ 和 $\{c_{k+2}-1,c_{k+3}-1,\dots,c_n+1-1\}$。这若上面两个集合相等，则两个集合不可能相等。所以 **$x=a_k$ 和 $x=a_{k+1}$ 至少有一个解**。

但是 $n = 2$ 是个特例，此时两边都是空集，我们考虑单独构造：$(a_1-x)b_1+(a_1+1-x)b_2$ 经过对 $x$ 的分讨发现无解，所以 $n=2$ 且 $a_1+1=a_2$ 时无解。若 $n > 2$，$a_k > 1$，$c_n + 1$ 和 $|c_1 - 1| + 1$ 都 $< m$，所以令 $b_k$ 或 $b_{k+1}$ 为 $m$ 即可。

时间复杂度 $\mathcal O(n\log n)$。
```cpp
namespace Loop1st {
struct Node {
    int v, id;
    bool operator < (const Node &A) const { return v < A.v; }
} a[N];
int b[N], c[N];
void Main(int tc) {
    int n, m; cin >> n >> m;
    for (int i = 1; i <= n; i++) cin >> a[i].v, a[i].id = i;
    sort(a + 1, a + n + 1);
    if (n == 2 && a[1].v + 1 == a[2].v) { cout << "-1\n"; return ; }
    int k = n / 2;
    if (n & 1) {
        int x = a[k + 1].v;
        for (int i = 1; i <= n; i++) c[i] = abs(a[i].v - x);
        for (int i = 1; i <= n; i++) if (i != k + 1) b[a[i].id] = abs(c[n - i + 1]);
        b[a[k + 1].id] = m;
        for (int i = 1; i <= n; i++) cout << b[i] << " \n"[i == n];
        return ;
    }
    if (a[k].v + 1 < a[k + 1].v) {
        int x = a[k].v + 1;
        for (int i = 1; i <= n; i++) c[i] = abs(a[i].v - x);
        for (int i = 1; i <= n; i++) b[a[i].id] = c[n - i + 1];
        for (int i = 1; i <= n; i++) cout << b[i] << " \n"[i == n];
        return ;
    }
    int x = a[k].v;
    for (int i = 1; i <= n; i++) c[i] = abs(a[i].v - x);
    b[a[k].id] = m;
    c[n]++;
    set<int>st;
    for (int i = 1; i < k; i++) st.insert(c[i]);
    for (int i = k + 2; i <= n; i++) if (st.count(c[i])) st.erase(c[i]);
    if (!st.empty()) {
        int p = 0;
        for (int i = 1; i < k; i++) if (c[i] == *st.begin()) {
            p = i; b[a[n].id] = b[a[k + 1].id] = c[i]; b[a[i].id] = c[n];
        }
        st.clear();
        for (int i = 1; i < k; i++) if (i != p) st.insert(i);
        for (int i = k + 2; i < n; i++) {
            int t = *st.begin();
            b[a[i].id] = c[t]; b[a[t].id] = c[i];
            st.erase(st.begin());
        }
        for (int i = 1; i <= n; i++) cout << b[i] << " \n"[i == n];
        return ;
    } 
    x++;
    for (int i = 1; i <= n; i++) c[i] = abs(a[i].v - x);
    b[a[k + 1].id] = m;
    c[1]++;
    for (int i = k + 2; i <= n; i++) st.insert(c[i]);
    for (int i = 1; i < k; i++) if (st.count(c[i])) st.erase(c[i]);
    int p = 0;
    for (int i = k + 2; i <= n; i++) if (c[i] == *st.begin()) {
        p = i; b[a[1].id] = b[a[k].id] = c[i]; b[a[i].id] = c[1];
    }
    st.clear();
    for (int i = k + 2; i <= n; i++) if (i != p) st.insert(i);
    for (int i = 2; i < k; i++) {
        int t = *st.begin();
        b[a[i].id] = c[t]; b[a[t].id] = c[i];
        st.erase(st.begin());
    }
    for (int i = 1; i <= n; i++) cout << b[i] << " \n"[i == n];
}

}
```
