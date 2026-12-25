## 分析

记 $c(x)$ 为 $x$ 的出现次数。枚举众数为 $x$，方案数为 $f(x)=\sum\limits_{i=1}^{\frac{p}{100}\cdot c(x)}\prod\limits_{y\ne x}^{}(\sum\limits_{j=0}^{i}\binom{c(y)}{j})$。答案就是 $\bigoplus\limits_{f(x)\bmod 2 = 1}^{}x$。
$$
\begin{aligned}\\
&(\sum\limits_{j=0}^{i}\binom{c(y)}{j})\bmod 2\\
&=(\sum\limits_{j=0}^{i}\binom{c(y)-1}{j}+\binom{c(y)-1}{j-1})\bmod 2\\
&=\binom{c(y)-1}{i}\bmod 2\\
&= [i \&(c(y)-1) = i]
\end{aligned}
$$
那么：
$$
\begin{aligned}\\
&(\sum\limits_{i=1}^{\frac{p}{100}\cdot c(x)}\prod\limits_{y\ne x}^{}[i \& (c(y) - 1) = i])\bmod 2\\
&=(\sum\limits_{i=1}^{\frac{p}{100}\cdot c(x)}\binom{\text{AND}_{y\ne x}^{} (c(y)-1)}{i})\bmod 2\\
&=(\binom{\text{AND}_{y\ne x}^{} (c(y)-1)-1}{\lfloor\frac{p}{100}\cdot c(x)\rfloor}-1)\bmod 2\\
&=[(\text{AND}_{y\ne x}^{} (c(y)-1) -1) \& (\lfloor\frac{p}{100}\cdot c(x)\rfloor) \ne (\lfloor\frac{p}{100}\cdot c(x)\rfloor)]
\end{aligned}
$$
一个区间只有 $O(\sqrt{n})$ 中出现次数，把它们找出来之后维护前后缀与即可。

考虑根号分治。

维护 $s(x),cnt(x)$ 表示出现次数不小于 $x$ 的数的异或和及其数量。那么出现次数等于 $x$ 的数的异或和就是 $s(x)\oplus s(x+1)$，数量为 $cnt(x) - cnt(x+1)$。对于 $x\le \sqrt{n}$ 就这么维护。

对于 $x>\sqrt{n}$，显然这样的数的数量也不超过 $\sqrt{n}$。暴力存具体是哪些数即可。

用回滚莫队跑。时间复杂度 $O(n\sqrt{n})$。

注意 $(\text{AND}_{y\ne x}^{} (c(y)-1) = 0$ 的情况。


## 代码

```cpp
const int N = 2e5 + 5e4 + 10;
int n, m;
int a[N], b[N], len;
int id[N], L[N], R[N], B;
struct query{ int l, r, p, id; } Q[N];
int ans[N];
int cnt[N], c[N], s[N], p[N], idx;
struct node{ int cnt, c, s; };
node q[N];
int idc;
int pre[N], suf[N];

il void solve(){ 
    n = rd, m = rd, B = sqrt(n);
    U(i, 1, n) a[i] = rd, b[++ len] = a[i];
    sort(b + 1, b + len + 1), len = unique(b + 1, b + len + 1) - (b + 1);
    U(i, 1, n) a[i] = lower_bound(b + 1, b + len + 1, a[i]) - b;
    U(i, 1, n){
        id[i] = ((i - 1) / B + 1);
        if(!L[id[i]]) L[id[i]] = i;
        R[id[i]] = i;
    }
    U(i, 1, m) Q[i] = {rd, rd, rd, i};
    sort(Q + 1, Q + m + 1, [](query x, query y){
        if(id[x.l] != id[y.l]) return id[x.l] < id[y.l];
        return x.r < y.r;
    });
    int I = 1;
    U(k, 1, id[n]){
        if(I > m || id[Q[I].l] > k) continue;
        U(i, 0, n) cnt[i] = c[i] = s[i] = 0; idx = 0;
        while(I <= m && id[Q[I].l] == k && id[Q[I].r] == k){
            U(u, Q[I].l, Q[I].r){
                ++ cnt[a[u]];
                ++ c[cnt[a[u]]];
                s[cnt[a[u]]] ^= b[a[u]];
            }
            pre[0] = suf[B + 1] = ((1 << 24) - 1);
            U(i, 1, B){
                pre[i] = pre[i - 1];
                if(c[i] - c[i + 1]) pre[i] &= (i - 1);
            }
            D(i, B, 1){
                suf[i] = suf[i + 1];
                if(c[i] - c[i + 1]) suf[i] &= (i - 1);
            }
            int res = 0;
            U(i, 1, B) if(c[i] - c[i + 1]){
                int vv = ((c[i] - c[i + 1] > 1 ? pre[B] : (pre[i - 1] & suf[i + 1]))) - 1;
                int uu = (Q[I].p * i) / 100;
                if((vv & uu) != uu && ~vv) res ^= (s[i] ^ s[i + 1]);
            }
            ans[Q[I].id] = res;
            U(u, Q[I].l, Q[I].r){
                s[cnt[a[u]]] = 0;
                c[cnt[a[u]]] = 0;
                -- cnt[a[u]];
            }      
            ++ I;     
        }
        int l = R[k], r = R[k] - 1;
        U(i, 0, n) cnt[i] = c[i] = s[i] = 0; idx = 0;
        while(I <= m && id[Q[I].l] == k){
            while(r < Q[I].r){
                ++ r;
                ++ cnt[a[r]];
                ++ c[cnt[a[r]]];
                s[cnt[a[r]]] ^= b[a[r]];
                if(cnt[a[r]] == B + 1) p[++ idx] = a[r];
            }
            int idx_ = idx; l = R[k];
            while(l > Q[I].l){
                -- l;
                ++ cnt[a[l]];
                ++ c[cnt[a[l]]];
                s[cnt[a[l]]] ^= b[a[l]];
                if(cnt[a[l]] == B + 1) p[++ idx] = a[l];
            }
            idc = 0;
            U(i, 1, B) if(c[i] - c[i + 1]){
                q[++ idc] = {i, c[i] - c[i + 1], s[i] ^ s[i + 1]};
            }
            U(i, 1, idx){
                q[++ idc] = {cnt[p[i]], 1, b[p[i]]};
            }
            pre[0] = suf[idc + 1] = ((1 << 24) - 1);
            U(i, 1, idc) pre[i] = (pre[i - 1] & (q[i].cnt - 1));
            D(i, idc, 1) suf[i] = (suf[i + 1] & (q[i].cnt - 1));
            int res = 0;
            U(i, 1, idc){
                int vv = ((q[i].c > 1) ? pre[idc] : (pre[i - 1] & suf[i + 1])) - 1;
                int uu = (Q[I].p * q[i].cnt) / 100;
                if((vv & uu) != uu && ~vv) res ^= q[i].s;
            }
            ans[Q[I].id] = res;
            while(l < R[k]){
                s[cnt[a[l]]] ^= b[a[l]];
                -- c[cnt[a[l]]];
                -- cnt[a[l]];
                ++ l;
            }
            idx = idx_;
            ++ I;
        }
    }
    U(i, 1, m) printf("%d\n", ans[i]);
	return ;
}
```
