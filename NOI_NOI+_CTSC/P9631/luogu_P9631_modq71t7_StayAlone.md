相当简单的题目。

跨越一年半，偶然间再次打开这道题，原来真的能看到自己的成长。

---------

查询实际上就是，问先手有多少种方案，使得操作后的异或和为 $0$。

先不考虑多余添加的石堆 $x$，这在本题中相当不重要。

如果先手拿第 $i$ 个石堆，则要求拿完后 $a_i\oplus\text{others}=0$，即 $a_i=\text{others}$。那么当 $a_i>\text{others}$ 时，贡献一种方案，否则不贡献方案。问题转化为求 $a_i>\text{others}$ 的数量。设区间异或和为 $s$，问题转化为求 $a_i>a_i\oplus s$ 的数量。

$s$ 是好求的，考虑怎样的 $a_i$ 能使得 $a_i>a_i\oplus s$。

考虑 $s$ 的 $\text{highbit}$，$a_i$ 异或 $s$ 时，更高位不变，$\text{highbit}$ 位取反，后面不管。则当且仅当 $a_i$ 的 $\text{highbit(s)}$ 位是 $1$，异或后变成 $0$，满足 $a_i>a_i\oplus s$。

因此只需要在线段树上维护异或和、每一位的数量。

区间取 $\max$ 只需额外维护区间最小值、次小值和最小值数量即可。时间复杂度 $\mathcal O(n\log n\log V)$。

一遍过了。

[AC record](https://www.luogu.com.cn/record/212434329)
```cpp
int n, m;

struct setr {
    #define STZ MAXN << 2
    int mi[STZ], sem[STZ], xr[STZ], mcnt[STZ], cnt[31][STZ], tag[STZ];

    il void pushup(int x) {
        if (mi[ls(x)] == mi[rs(x)]) {
            mi[x] = mi[ls(x)]; mcnt[x] = mcnt[ls(x)] + mcnt[rs(x)];
            sem[x] = min(sem[ls(x)], sem[rs(x)]);
        } else if (mi[ls(x)] < mi[rs(x)]) {
            mi[x] = mi[ls(x)]; mcnt[x] = mcnt[ls(x)];
            sem[x] = min(sem[ls(x)], mi[rs(x)]);
        } else {
            mi[x] = mi[rs(x)]; mcnt[x] = mcnt[rs(x)];
            sem[x] = min(sem[rs(x)], mi[ls(x)]);
        } xr[x] = xr[ls(x)] ^ xr[rs(x)];
        rep1(i, 0, 30) cnt[i][x] = cnt[i][ls(x)] + cnt[i][rs(x)];
    }

    il void change(int x, int v) {
        if (v <= mi[x]) return;
        rep1(i, 0, 30) cnt[i][x] += ((v >> i & 1) - (mi[x] >> i & 1)) * mcnt[x];
        (mcnt[x] & 1) && (xr[x] ^= mi[x] ^ v);
        mi[x] = tag[x] = v;
    }

    il void pushdown(int x) {
        if (!~tag[x]) return;
        change(ls(x), tag[x]); change(rs(x), tag[x]); tag[x] = -1;
    }

    il void init(int x, int l, int r) {
        tag[x] = -1;
        if (l == r) {
            int &v = mi[x]; read(v); sem[x] = inf; xr[x] = v; mcnt[x] = 1;
            rep1(i, 0, 30) cnt[i][x] = v >> i & 1;
            return;
        } int mid = l + r >> 1;
        init(ls(x), l, mid); init(rs(x), mid + 1, r);
        pushup(x);
    }

    il int query_xor(int x, int l, int r, int ql, int qr) {
        if (l > qr || r < ql) return 0;
        if (l >= ql && r <= qr) return xr[x];
        int mid = l + r >> 1; pushdown(x);
        return query_xor(ls(x), l, mid, ql, qr) ^ query_xor(rs(x), mid + 1, r, ql, qr);
    }

    il int query(int x, int l, int r, int ql, int qr, int k) {
        if (l > qr || r < ql) return 0;
        if (l >= ql && r <= qr) return cnt[k][x];
        int mid = l + r >> 1; pushdown(x);
        return query(ls(x), l, mid, ql, qr, k) + query(rs(x), mid + 1, r, ql, qr, k);
    }

    il void chkmax(int x, int l, int r, int ql, int qr, int k) {
        if (l > qr || r < ql) return;
        if (k <= mi[x]) return;
        if (l >= ql && r <= qr && k < sem[x]) return change(x, k);
        int mid = l + r >> 1; pushdown(x);
        chkmax(ls(x), l, mid, ql, qr, k); chkmax(rs(x), mid + 1, r, ql, qr, k);
        pushup(x);
    }
} T;

il int highbit(int x) {
    if (!x) return -1;
    int c = 0;
    while (x) x >>= 1, ++c;
    return c - 1;
}

int main() {
	read(n, m); T.init(1, 1, n);
	int op, l, r, x; while (m--) {
		read(op, l, r, x);
		if (op == 1) T.chkmax(1, 1, n, l, r, x);
        else {
            int v = highbit(T.query_xor(1, 1, n, l, r) ^ x);
            printf("%d\n", ~v ? T.query(1, 1, n, l, r, v) + (x >> v & 1) : 0);
        }
	}
}
```
