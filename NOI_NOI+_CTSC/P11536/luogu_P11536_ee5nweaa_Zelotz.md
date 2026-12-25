扫描线，对于一个右端点 $e$，考虑判断区间 $[s,e]$ 是否合法。

先把所有幕布右端点 $r\le e$ 的幕布都加入。 

若存在一组幕布子集，其并集恰好等于 $[s,e]$，则：

- **完全覆盖**：任意 $x\in[s,e]$，都被选中幕布中的至少一个区间覆盖。
-  **不越界**：所选的每个幕布 $[l_i,r_i]$ 都必须满足 $s\le l_i\le r_i\le e$，否则会“多遮”到 $[s,e]$ 之外。  

容易发现，满足这两个条件的幕布子集能覆盖区间 $[s,e]$ 是充分且必要的。

对于每个点 $x$ 维护覆盖它的线段中最靠右的左端点 $f_x$，即 满足 $l_i\le x \le r_i$ 中最大的 $l_i$。其初始值为 $0$。

对于询问 $[s,e]$，只要对于所有 $x\in [s,e]$，都有 $f_x \ge s$ 则满足了**不越界**，都有 $f_x \neq 0$ 则满足了**完全覆盖**，所以只需要满足 $\min_{x=s}^e f_x \ge s$ 即可。而此时的幕布子集恰好覆盖了 $[s,e]$，所以实际上 $\min_{x=s}^e f_x = s$。

```
const int N = 5e5 + 5;
int n, m, q;
int tag[N << 2], tr[N << 2];
#define ls (id << 1)
#define rs (id << 1 | 1)
#define mid (l + r >> 1)
void pd(int id) {
    tag[ls] = max(tag[ls], tag[id]);
    tag[rs] = max(tag[rs], tag[id]);
    tr[ls] = max(tr[ls], tag[id]);
    tr[rs] = max(tr[rs], tag[id]);
    tag[id] = 0;
}
void mdf(int l, int r, int x, int y, int k, int id) {
    if (l > y || r < x) return ;
    if (l >= x && r <= y) {
        tag[id] = max(tag[id], k);
        tr[id] = max(tr[id], k);
        return ;
    }
    pd(id);
    mdf(l, mid, x, y, k, ls), mdf(mid + 1, r, x, y, k, rs);
    tr[id] = min(tr[ls], tr[rs]);
}
int qry(int l, int r, int x, int y, int id) {
    if (l > y || r < x) return 2e9;
    if (l >= x && r <= y) return tr[id];
    pd(id);
    return min(qry(l, mid, x, y, ls), qry(mid + 1, r, x, y, rs));
}
vector<int> add[N];
vector<PII> ask[N];
bool ans[N];
signed main() {
    cin >> n >> m >> q;
    R(i, 1, m) {
        int l, r; cin >> l >> r;
        add[r].push_back(l);
    }
    R(i, 1, q) {
        int l, r; cin >> l >> r;
        ask[r].push_back({l, i});
    }
    R(i, 1, n) {
        for (int l : add[i]) {
            mdf(1, n, l, i, l, 1);
        }
        for (auto [l, id] : ask[i]) {
            int r = qry(1, n, l, i, 1);
            if (l == r) {
                ans[id] = 1;
            } 
        }
    }
    R(i, 1, q) {
        cout << (ans[i] ? "YES" : "NO") << '\n';
    }
    return 0;
}
```
