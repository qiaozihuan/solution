注意答案式子是无序点对，以下不再说明了。

称链上的边为**树边**，其他为**非树边**，在树边中不被任何非树边覆盖的为**割边**，否则为**普通边**（显然这些名字是有道理的）。考虑分类讨论两个边的位置。

- 两个都是割边

此时整个图被两条边割掉了大小为 $siz_1,siz_2$ 的两个连通块，那么答案是 

$$4siz_1siz_2\\+2siz_1(n-siz_1-siz_2)\\+2siz_2(n-siz_1-siz_2)\\=2siz_1(n-siz_1)+2siz_2(n-siz_2)$$

第一项是 $2$ 的贡献，后面两项是 $1$ 的贡献。

- 一个是割边，一个不是割边

这样显然是不优的因为你第二步相当于什么都没做。

- 两个都是普通边

此时这两个边**被非树边覆盖**的边集合应该是相同的，不然答案显然是 $0$。假设我们取的是边 $(i,i+1)$ 和 $(j,j+1)$ 其中 $j>i$，那么中间 $[i+1,j]$ 的部分就被你割下来了，答案应该是

$$2(j-i)(n-j+i)$$

- 一个是普通边，一个是非树边

此时这个普通边只能被**单独这一条非树边**覆盖，不然答案显然是 $0$。假设取的树边是 $(i,i+1)$，那么你将得到前后两个连通块，答案应该是

$$2i(n-i)$$

答案就是上面这些东西取 $\max$。

---

考虑一种对于树边维护覆盖它的非树边集合的方式：使用随机异或哈希，直接就是链修改，差分一下即可。

:::info[什么是随机异或哈希]{open}
给所有可能出现的元素赋值一个随机的 $64$ 位二进制数作为 $key$，两个集合相等当且仅当这两个集合的 $\oplus key$ 相等，正确率显然非常高。
::::

这样我们就能够轻易判断第一种和第三种情况了。第二种情况也显然可以 $O(n^2)$ 暴力了。这里给下第二种情况的暴力代码。

```cpp
for (int i = 1, x, y; i <= m; i++) {
    x = rd(); y = rd();
    int t = rnd();
    if (x > y) swap(x, y);
    w[x] ^= t; w[y] ^= t; vis[t] = 1;
} 
for (int i = 1; i < n; i++) w[i] ^= w[i - 1]; 
for (int i = 1; i <= n; i++) {
    for (int j = i + 1; j <= n; j++) {
        if (w[i] == w[j]) ans = max(ans, 2 * (j - i) * (n - j + i));
    }
}
```

优化也比较显然，因为根据二次函数的图像我们知道 $x(n-x)$ 显然会在 $x$ 比较接近 $\frac n 2$ 的时候取到最大值，所以直接考虑二分 $x$ 的大概位置即可。

完整代码非常简洁优雅，为了符合交互格式（而不是模拟赛的标准 IO 格式）让 AI 帮我重写了代码。

```cpp
#include <vector>
#include <algorithm>
#include <map>
#include <random>
#include <chrono>

long long findEdges(int N, std::vector<int> A, std::vector<int> B) {
    int M = A.size();
    long long n = N;
    
    std::mt19937_64 rnd(292711);
    std::vector<long long> w(N + 1, 0);
    std::map<long long, bool> vis;

    for (int i = 0; i < M; i++) {
        int x = A[i];
        int y = B[i];
        long long t = rnd();
        if (x > y) std::swap(x, y);
        w[x] ^= t;
        w[y] ^= t;
        vis[t] = true;
    }

    long long ans = 0;
    long long mx = 0, se = 0;
    std::vector<std::pair<long long, int>> vec;

    for (int i = 1; i < N; i++) {
        w[i] ^= w[i - 1];
        long long val = 2LL * i * (n - i);
        if (vis[w[i]]) {
            ans = std::max(ans, val);
        }
        if (!w[i]) {
            if (val > mx) {
                se = mx;
                mx = val;
            } else if (val > se) {
                se = val;
            }
        } else {
            vec.push_back({w[i], i});
        }
    }

    std::sort(vec.begin(), vec.end());

    for (size_t i = 0, j; i < vec.size(); i = j + 1) {
        std::vector<int> v;
        v.push_back(vec[i].second);
        for (j = i; j + 1 < vec.size() && vec[j + 1].first == vec[i].first; j++) {
            v.push_back(vec[j + 1].second);
        }
        for (size_t k = 0; k < v.size(); k++) {
            int p = std::lower_bound(v.begin(), v.begin() + k, v[k] - n / 2) - v.begin();
            auto calc = [&](int idx) {
                long long vi = v[k], vj = v[idx];
                return 2LL * (vi - vj) * (n - vi + vj);
            };
            for (int x : {p - 1, p, p + 1}) {
                int target = std::max(0, std::min((int)v.size() - 1, x));
                ans = std::max(ans, calc(target));
            }
        }
    }

    return std::max(ans, mx + se);
}
```
