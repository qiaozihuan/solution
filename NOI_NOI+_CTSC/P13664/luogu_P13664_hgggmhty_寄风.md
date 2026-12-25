首先你要注意到一直删行或列是一定不劣的。大概意思是，如果你在删除行的过程中混杂了一些删除列，那么之后删除的行的 $\operatorname{mex}$ 一定是不增的。删除列的过程中混杂了一些删除行的话同理。

那么问题转化为询问一个子矩阵所有行的 $\operatorname{mex}$ 的 $\min$ 和所有列的 $\operatorname{mex}$ 的 $\min$ 的 $\max$。

考虑把行列分开做，因为这两个本质上是一样的，所以你只需要解决一个，下面解决询问一个子矩阵所有行的 $\operatorname{mex}$ 的 $\min$。

考虑整体二分，设当前答案在 $[l,r]$ 之间，二分中点为 $mid$，则我们需要判断 $[1,mid]$ 中的数是否都在子矩阵的所有行中出现过。

对子矩阵的左方向的边（也就是 $y_1$）从大到小扫描线，令当前扫到了第 $u$ 列，对每一行 $x$ 维护一个 $w_x$，表示第 $x$ 行最小的列数 $v$ 使得 $[u,v]$ 中出现了 $[1,mid]$ 中的所有数。

考虑如何维护 $w$，考虑加入一个在第 $r$ 行，第 $c$ 列，值为 $val$ 的点，那么我们需要快速更新 $w_r$。考虑对于每一行数维护一个 set，维护这一行中所有在 $[1,mid]$ 中的数字的 $\ge u$ 的最小出现位置，同时对于每一行，对于所有在 $[1,mid]$ 中的数字，维护一个它 $\ge u$ 的最小出现位置。实现上，你可以把行数和值当成二元组哈希，开 unordered_map 维护即可。那么加入一个点就很好处理了，删掉这个点上一次的最小出现位置并且加入这个点的位置，因为你是对子矩阵的左方向的边（也就是 $y_1$）从大到小扫描的，所以这是对的。然后你更新了这一行的 set 之后，就可以重算 $w_x$ 了，在 set 中拿出最大值就是最新的 $w_x$ 了，这显然是对的。

那么考虑如何 check，你发现你要快速知道 $w_x$ 的最大值，再加上前面要支持快速单点更新 $w_x$，线段树维护 $w$ 即可。

但是这样子你发现你每次 check 的复杂度是 $O(mid)$ 的，复杂度是错的。

回归整体二分的本质，我们当前整体二分的当前答案在 $[l,r]$ 之间，那么 $[1,l-1]$ 之间的数一定在当前这些子矩阵的每一行都出现过。

那么你把上面的 $[1,mid]$ 改成 $[l,mid]$，这样每次 check 的复杂度就是 $O(mid-l)$ 的，那么根据整体二分的复杂度分析复杂度就是对的了。

视 $n\times m$ 与 $q$ 同阶，则总时间复杂度为 $O(q\log^2 q)$。

代码核心部分（其中 $d$ 为单点修改区间求 $\max$ 的线段树，请读者自行实现）：
```cpp
struct nd {
    int r, c, v;
};
struct qry {
    int x1, y1, x2, y2, id;
};

struct node {
    struct st {
        int ct = 0;
        std::multiset<int> S;
    };

    int R, C, up;
    std::vector<nd> pt;
    std::vector<qry> qs;
    std::vector<int> ans, res;
    SGT d;

    inline void solve(int l, int r, const std::vector<int> &nq, const std::vector<int> &np) {
        if (nq.empty()) {
            return;
        }

        if (l == r) {
            for (auto id : nq) {
                ans[qs[id].id] = l;
            }
            return;
        }

        int mid = (l + r) >> 1;

        std::vector<int> lp, rp;
        for (int id : np) {
            if (pt[id].v <= mid) {
                lp.push_back(id);
            } else {
                rp.push_back(id);
            }
        }

        std::vector<int> lq, rq, tp1 = lp, tp2 = nq;

        std::sort(tp1.begin(), tp1.end(), [&](int a, int b) {
            return pt[a].c > pt[b].c;
        });
        std::sort(tp2.begin(), tp2.end(), [&](int a, int b) {
            return qs[a].y1 > qs[b].y1;
        });

        
        std::unordered_map<int, st> mp1;

        std::unordered_map<u64, int> mp2;

        auto hsh = [](int r, int v) -> u64 {
            return (u64)r << 21 | v;
        };

        std::vector<int> tp;
        std::vector<char> vis(R + 1, 0);

        int pos = 0;
        for (auto v : tp2) {
            while (pos < (int)tp1.size() && pt[tp1[pos]].c >= qs[v].y1) {
                auto &p = pt[tp1[pos++]];

                int id = p.v - l;
                if (id < 0 || id >= mid - l + 1) {
                    continue;
                }

                u64 k = hsh(p.r, id);
                int lst = -1;
                
                if (mp2.count(k)) {
                    lst = mp2[k];
                }

                if (lst == -1 || p.c < lst) {
                    auto &nw = mp1[p.r];
                    if (lst != -1) {
                        nw.S.erase(nw.S.find(lst));
                    } else {
                        nw.ct++;
                    }

                    nw.S.insert(p.c);
                    mp2[k] = p.c;

                    int v = (nw.ct == mid - l + 1) ? (*nw.S.rbegin()) : inf;

                    if (res[p.r] ^ v) {
                        if (!vis[p.r]) {
                            vis[p.r] = 1;
                            tp.push_back(p.r);
                        }
                        res[p.r] = v;
                        d.upd(p.r, v);
                    }
                }
            }

            int mx = d.qry(qs[v].x1, qs[v].x2);
            if (mx <= qs[v].y2) {
                rq.push_back(v);
            } else {
                lq.push_back(v);
            }
        }

        for (auto v : tp) {
            res[v] = inf;
            d.upd(v, inf);
        }

        solve(l, mid, lq, lp);
        solve(mid + 1, r, rq, rp);
    }

    inline void wk() {
        res.assign(R + 1, inf), ans.assign(qs.size() + 1, 0);
        d.resize(R + 1);

        std::vector<int> qid(qs.size()), pid(pt.size());
        std::iota(qid.begin(), qid.end(), 0), std::iota(pid.begin(), pid.end(), 0);

        solve(0, up, qid, pid);
    }
};
