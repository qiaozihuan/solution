尝试给出一个可读性很强的代码。

> 给定一个 $n \times n$ 的矩阵 $A$，支持 $q$ 次操作：
>
> - 给定 $x_1,y_1,x_2,y_2$，将子矩阵 $[x_1,x_2] \times [y_1,y_2]$ 逆时针旋转 $90\degree$。保证 $x_1-y_1=x_2-y_2$。
> - 给定 $x_1,y_1,x_2,y_2,\delta$，令子矩阵 $[x_1,x_2 ] \times [y_1,y_2]$ 加上 $\delta$。
>
> 所有操作结束后输出矩阵 $A$。
>
> $n, q \le 3 \times 10^3$，8 秒，1024 MB。

考虑性质 B，我们类比 DLX 维护双向十字链表，旋转时将子矩阵的外围指针断开，按照新的位置关系连回去。单次修改的复杂度 $O(n)$。

对于加法操作，直观的想法是做二维差分，但直接维护差分矩阵是困难的。我们考虑将差分值放到十字链表的指针上，对于一个格子，维护其四个方向的权值差：

![](https://cdn.luogu.com.cn/upload/image_hosting/ejrb90lv.png?x-oss-process=image/resize,m_lfit,w_300)

于是加法操作找到修改矩形的四周，更新一对指针的差值即可。输出矩阵只要根据差值推一遍。

我们注意到，旋转不改变 4 条边的相对循环顺序，只要知道返祖边的方向，在其上加一个偏移量就能找到正确方向。不妨在 $n \times n$ 的矩阵外围建一圈不会被旋转的哨兵节点，从哨兵点出发容易找到操作矩形。

![](https://cdn.luogu.com.cn/upload/image_hosting/2s5dfypf.png)

旋转需要进行断边重连，注意到上述寻找过程可以同步求出每个点的真实权值，故直接用真实值更新权值差即可。

复杂度 $O(n^2+nq)$。实现时可以维护迭代器类似物，记录当前朝向和父亲节点，简化代码编写。

```cpp line-numbers
const int N = 3005;
int n, q;
mint a[N][N];

enum {U, L, D, R};
struct node {
    node* to[4]; mint d[4];
    int id(node* x) {return find(to, to + 4, x) - to;}
} pool[N][N];
struct cursor {
    node *p, *ls;
    mint v; int d;
    cursor(node* _p, int _d = D) : p(_p), ls(nullptr), v(0), d(_d) {}
    cursor& move(int to) {
        int i = ls ? p->id(ls) : 0, k = (to - (d + 2) + 4) % 4;
        v += p->d[(i+k) % 4], d = to;
        tie(p, ls) = make_pair(p->to[(i+k)%4], p);
        return *this;
    }
};
node *A[N][N];

void build() {
    for (int i = 0; i <= n+1; i++)
        for (int j = 0; j <= n+1; j++) A[i][j] = &pool[i][j];
    for (int i = 0; i <= n+1; i++)
        for (int j = 0; j <= n+1; j++) {
            if (i>0) A[i][j]->to[U] = A[i-1][j], A[i][j]->d[U] = a[i-1][j] - a[i][j];
            if (j>0) A[i][j]->to[L] = A[i][j-1], A[i][j]->d[L] = a[i][j-1] - a[i][j];
            if (i<=n) A[i][j]->to[D] = A[i+1][j], A[i][j]->d[D] = a[i+1][j] - a[i][j];
            if (j<=n) A[i][j]->to[R] = A[i][j+1], A[i][j]->d[R] = a[i][j+1] - a[i][j];
        }
}

cursor find(int x, int y) {
    cursor p(A[0][0]); 
    for (int i = 0; i < x; i++) p.move(D);
    for (int i = 0; i < y; i++) p.move(R); 
    return p;
}

void split(int x1, int y1, int x2, int y2, vector<cursor>* in, vector<cursor>* out) {
    cursor p = find(x1 - 1, y1);
    for (int j = y1; j <= y2; j++) out[U].emplace_back(p), p.move(R);
    p.move(D);
    for (int i = x1; i <= x2; i++) out[R].emplace_back(p), p.move(D);
    p.move(L);
    for (int j = y2; j >= y1; j--) out[D].emplace_back(p), p.move(L);
    p.move(U);
    for (int i = x2; i >= x1; i--) out[L].emplace_back(p), p.move(U);
    auto inner = [&](const vector<cursor>& out, int d) {
        vector<cursor> in = out;
        for (auto& p : in) p.move(d);
        return in;
    };
    for (int d : {U, L, D, R}) in[d] = inner(out[d], (d+2)%4);
}

void rotate(int x1, int y1, int x2, int y2) {
    vector<cursor> in[4], out[4];
    split(x1, y1, x2, y2, in, out);
    auto link = [](cursor& out, cursor& in, cursor& out0, cursor& in0) -> void {
        int x = out.p->id(out0.p), y = in.p->id(in0.p);
        out.p->to[x] = in.p, in.p->to[y] = out.p;
        out.p->d[x] = in.v - out.v, in.p->d[y] = out.v - in.v; 
    };
    for (int d : {U, L, D, R})
        for (int i = 0; i < (int)out[d].size(); i++) 
            link(out[d][i], in[(d+3)%4][i], in[d][i], out[(d+3)%4][i]);
}
void update(int x1, int y1, int x2, int y2, mint c) {
    vector<cursor> in[4], out[4];
    split(x1, y1, x2, y2, in, out);
    auto add = [&](cursor& out, cursor& in) -> void {
        int x = out.p->id(in.p), y = in.p->id(out.p);
        out.p->d[x] += c, in.p->d[y] -= c;
    };
    for (int d : {U, L, D, R}) 
        for (int i = 0; i < (int)in[d].size(); i++) 
            add(out[d][i], in[d][i]);
}
void recalc() {
    cursor p = find(1, 0);
    for (int i = 1; i <= n; i++) {
        cursor q = p; q.move(R);
        for (int j = 1; j <= n; j++) a[i][j] = q.v, q.move(R);
        p.move(D);
    }
}

void _main() {
    cin >> n >> q;
    for (int i = 1; i <= n; i++) {
        mod998244353 cur = 1;
        for (int j = 1; j <= n; j++) cur *= i+1, a[i][j] = cur.val;
    }
    build();
    for (int op, x1, y1, x2, y2, c; q--; ) {
        cin >> op >> x1 >> y1 >> x2 >> y2;
        if (op == 1) rotate(x1, y1, x2, y2);
        else cin >> c, update(x1, y1, x2, y2, c);
    }
    recalc();
    mint res = 0, q = 12345;
    for (int i = 1; i <= n; i++)
        for (int j = 1; j <= n; j++) res += q * a[i][j], q *= 12345;
    cout << res;
}
```
