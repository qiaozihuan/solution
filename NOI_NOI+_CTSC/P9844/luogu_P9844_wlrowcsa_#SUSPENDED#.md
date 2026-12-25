派蒙和荧妹可爱捏！但是没有芙芙可爱！

---

Solution：

先给出一个不需要了解矩乘的做法的推导。

假设每次都对整个序列进行操作，设当前整个序列的和为 $sum_0$，平方和为 $sqr_0$，考虑观察一下一次操作后这两个值会怎么变化。

假设对序列中所有数都加上 $x_1$，那么操作之后有：

$$\begin{aligned} sum_1&=\sum\limits^n_{i=1}(a_i+x_1)\\&=sum_0+nx_1 \end{aligned}$$

$$\begin{aligned} sqr_1&=\sum\limits^n_{i=1}(a_i+x_1)^2\\&=\sum\limits^n_{i=1}a_i^2+2x_1\sum\limits^n_{i=1}a_i+nx_1^2 \\&=sqr_0+2sum_0\times x_1+nx_1^2 \end{aligned}$$

假设下一次操作对所有数都加上 $x_2$，同理可得：

$$\begin{aligned}sum_2&=\sum\limits^n_{i=1}(a_i+x_1+x_2)\\&=sum_0+nx_1+nx_2\end{aligned}$$

$$\begin{aligned} sqr_2&=\sum\limits^n_{i=1}(a_i+x_1+x_2)^2\\&=\sum\limits^n_{i=1}(a_i+x_1)^2+2x_2\sum\limits^n_{i=1}(a_i+x_1)+nx_2^2\\&=\sum\limits^n_{i=1}a_i^2+2(x_1+x_2)\sum\limits^n_{i=1}a_i+n(x_1+x_2)^2\\&=sqr_0+2sum_0\times(x_1+x_2)+n(x_1+x_2)^2 \end{aligned}$$

所以归纳得到第 $k$ 次操作之后：

$$sum_k=sum_0+n\sum\limits^k_{i=1}x_i$$

$$sqr_k=sqr_0+2sum_0\sum\limits^k_{i=1}x_i+n(\sum\limits^k_{i=1}x_i)^2$$

由于询问具有可差分性，所以询问可以拆成：

$$\sum\limits^{r_k}_{i=0}\sum\limits^{r_k}_{j=l_k}a_{i,j}^2-\sum\limits^{l_k-1}_{i=0}\sum\limits^{r_k}_{j=l_k}a_{i,j}^2 \pmod{10^9+7}$$

因此再维护一个 $ans_k=\sum\limits^k_{i=0}sqr_i$，类似上面的推导可以得到：

$$ans_1=ans_0+sqr_0+2sum_0\times x_1+nx_1^2$$

$$ans_2=ans_0+2sqr_0+2sum_0\times (2x_1+x_2)+n[x_1^2+(x_1+x_2)^2]$$

$$ans_k=ans_0+k\times sqr_0+2sum_0\sum\limits^k_{i=1}\sum\limits^i_{j=1}x_j+n\sum\limits^k_{i=1}(\sum\limits^i_{j=1}x_j)^2$$

于是我们需要维护 $5$ 个懒标记，其更新分别如下（括号内为其意义，即所代表的值）：

- $tag_1 \rightarrow tag_1+1(tag_1=k)$。

- $tag_2 \rightarrow tag_2+x(tag_2=\sum\limits^k_{i=1}x_i)$。

- $tag_3 \rightarrow tag_3+2x\times tag_2+x^2(tag_3=(\sum\limits^k_{i=1}x_i)^2)$。

- $tag_4 \rightarrow tag_4+tag_2+x(tag_4=\sum\limits^k_{i=1}\sum\limits^i_{j=1}x_j)$。

- $tag_5\rightarrow tag_5+tag_3+2x\times tag_2+x^2(tag_5=\sum\limits^k_{i=1}(\sum\limits^i_{j=1}x_j)^2)$。

接下来，只需要抓一颗线段树，把这种方法推广到区间修改上。对于没有操作到的区间，因为 $ans_k$ 仍然会发生变化，因此可以看作是给没操作的地方做了一个 $x=0$ 的操作。把询问拆成两个询问后，将询问按时间排序，就变成了区间修改+区间查询了。


---

以上是完全不需要矩乘的做法。

当然如果我们接触过一些基础的线性代数知识，那么就不太需要毒瘤的分析了。

这里设 $len$ 为区间长度，那么可以得到如下矩乘式：

$$\begin{bmatrix} ans_k \\ sqr_k \\ sum_k \\ len \end{bmatrix} = \begin{bmatrix} 1 & 1 & 2x_i & x_i^2 \\ 0 & 1 & 2x_i & x_i^2 \\ 0 & 0 & 1 & x_i \\ 0 & 0 & 0 & 1 \end{bmatrix} \times \begin{bmatrix} ans_{k-1} \\ sqr_{k-1} \\ sum_{k-1} \\ len \end{bmatrix}$$

其中 $ans_k,sqr_k,sum_k$ 与上文中的意义相同。

没有被操作的区间相当于乘上了 $x_i=0$ 对应的矩阵。

使用矩乘来维护懒标记，其余类似，这样就做完了，最后记得刚开始时初始化单位矩阵。时间复杂度 $O(m \log n+q \log n)$。



---

这样的写法虽然在洛谷已经可以通过，但是由于矩乘较大的常数，跑的比较慢。

这里有一个简单的常数优化：观察到无论怎么乘，都只有右上角部分矩乘的结果会改变。所以手动计算右上角部分矩乘的结果，常数会减小一半。

这样可以稍微跑的轻松一点，也获得了你谷目前最优解。


---

Main code：


```cpp
struct operation { int l, r, x; } op[maxn];
struct query { int l, r, t, sgn, id; } qry[maxn << 1];
struct Matrix {
    int a[4][4];
    Matrix() { memset(a, 0, sizeof(a)); }
    void init() {
        memset(a, 0, sizeof(a));
        for(int i = 0; i < 4; i++) a[i][i] = 1;
    }
} I;
bool operator != (Matrix &A, Matrix &B) {
    for(int i = 0; i < 4; i++) 
        for(int j = 0; j < 4; j++)
            if(A.a[i][j] != B.a[i][j]) return true;
    return false;
}
Matrix operator * (Matrix &A, Matrix &B) {
    Matrix c = I;
    for(int i = 0; i < 4; i++)
        for(int j = i + 1; j < 4; j++)
            for(int k = 0; k < 4; k++)
                c.a[i][j] = (c.a[i][j] + 1ll * A.a[i][k] * B.a[k][j]) % mod;
    return c;
}

struct trd {
    int sum3, sum2, sum, len;
    Matrix tag;
} w[maxn << 2];

#define lson (u << 1)
#define rson (u << 1 | 1)
void update(int u) {
    w[u].sum3 = (w[lson].sum3 + w[rson].sum3) % mod;
    w[u].sum2 = (w[lson].sum2 + w[rson].sum2) % mod;
    w[u].sum = (w[lson].sum + w[rson].sum) % mod;
}
void calc(int &a, int &b, int &c, int &d, Matrix &mt) {
    int vec[4] = {a, b, c, d}, res[4] = {0, 0, 0, 0};
    for(int i = 0; i < 3; i++)
        for(int j = 0; j < 4; j++)
            res[i] = (res[i] + 1ll * vec[j] * mt.a[i][j]) % mod;
    a = res[0]; b = res[1]; c = res[2];
}
void pushdown(int u) {
    calc(w[lson].sum3, w[lson].sum2, w[lson].sum, w[lson].len, w[u].tag);
    calc(w[rson].sum3, w[rson].sum2, w[rson].sum, w[rson].len, w[u].tag);
    w[lson].tag = w[u].tag * w[lson].tag;
    w[rson].tag = w[u].tag * w[rson].tag;
    w[u].tag.init();
}
void build(int u, int l, int r) {
    w[u].tag.init();
    w[u].len = r - l + 1;
    if(l == r) {
        w[u].sum3 = 0;
        w[u].sum2 = 1ll * a[l] * a[l] % mod;
        w[u].sum = a[l];
        return;
    }
    int mid = (l + r) >> 1;
    build(lson, l, mid);
    build(rson, mid + 1, r);
    update(u);
}
void modify(int u, int l, int r, int L, int R, int x) {
    if(L > R) return;
    if(L <= l && r <= R) {
        Matrix tmp;
        tmp.a[0][0] = tmp.a[0][1] = 1, tmp.a[0][2] = (x + x) % mod, tmp.a[0][3] = 1ll * x * x % mod;
        tmp.a[1][1] = 1, tmp.a[1][2] = tmp.a[0][2], tmp.a[1][3] = tmp.a[0][3];
        tmp.a[2][2] = 1, tmp.a[2][3] = x;
        tmp.a[3][3] = 1;
        calc(w[u].sum3, w[u].sum2, w[u].sum, w[u].len, tmp);
        w[u].tag = tmp * w[u].tag;
        return;
    }
    if(w[u].tag != I) pushdown(u);
    int mid = (l + r) >> 1;
    if(L <= mid) modify(lson, l, mid, L, R, x);
    if(R > mid) modify(rson, mid + 1, r, L, R, x);
    update(u);
}
int ask(int u, int l, int r, int L, int R) {
    if(L <= l && r <= R) return w[u].sum3;
    if(w[u].tag != I) pushdown(u);
    int mid = (l + r) >> 1, res = 0;
    if(L <= mid) res = ask(lson, l, mid, L, R);
    if(R > mid) res = (res + ask(rson, mid + 1, r, L, R)) % mod;
    return res;
}

int main() {
    for(int i = 0; i < 4; i++) I.a[i][i] = 1;
    n = read(); m = read(); q = read();
    for(int i = 1; i <= n; i++) a[i] = (read() + mod) % mod;
    op[0] = {1, n, 0};
    for(int i = 1; i <= m; i++) op[i].l = read(), op[i].r = read(), op[i].x = (read() + mod) % mod;
    for(int i = 1; i <= q; i++) {
        int l = read(), r = read(), x = read(), y = read();
        qry[i] = {l, r, x - 1, -1, i};
        qry[i + q] = {l, r, y, 1, i};
    }
    q <<= 1;
    sort(qry + 1, qry + 1 + q, [&](auto x, auto y) { return x.t < y.t; });
    build(1, 1, n);
    int now = 0;
    while(now < q && qry[now + 1].t == -1) now++;
    for(int i = 0; i <= m; i++) {
        modify(1, 1, n, 1, op[i].l - 1, 0);
        modify(1, 1, n, op[i].l, op[i].r, op[i].x);
        modify(1, 1, n, op[i].r + 1, n, 0);
        while(now < q && qry[now + 1].t <= i) {
            now++;
            int res = ask(1, 1, n, qry[now].l, qry[now].r);
            if(qry[now].sgn == 1) ans[qry[now].id] = (ans[qry[now].id] + res) % mod;
            else ans[qry[now].id] = (ans[qry[now].id] - res + mod) % mod;
        }
    }
    for(int i = 1; i <= q / 2; i++) printf("%d\n", ans[i]);
...
```
