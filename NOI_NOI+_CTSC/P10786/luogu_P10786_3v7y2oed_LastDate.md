### $15$ 分

属于阅读理解题。直接把每两个位置都比较一下，然后开一个桶，出现次数最多的就是答案。

```cpp
int richest(int n, int t, int s) {
        std::vector<int> a, b;
        for (int i = 0; i < n; ++i)
            for (int j = i + 1; j < n; ++j)
                a.emplace_back(i), b.emplace_back(j);
        std::vector<int> c = ask(a, b);
        for (int i = 0; i < 200100; ++i)
            box[i] = 0;
        for (auto &val : c)
            ++box[val];
        for (int i = 0; i < n; ++i)
            if (box[i] >= n - 1) return i;
        return -1;
}
```

### $27$ 分

考虑对序列分治。将序列分为左、右两个部分，若序列此时长度为 $1$ 则该序列最大的元素一定为这个唯一的元素，否则比较左、右两个部分，让长度为 $n$ 的序列剩余 $\lceil\frac{n}{2}\rceil$ 个元素并继续分治即可。需要花费 $20$ 次操作，总比较次数为 $999999$。

```cpp
int richest(int n, int t, int s) {
    std::vector<int> v;
    for (int i = 0; i < n; ++i)
        v.emplace_back(i);
    while (v.size() > 1) {
        std::vector<int> a, b;
        for (int j = 1; j < v.size(); j += 2)
            a.emplace_back(v[j - 1]), b.emplace_back(v[j]);
        int t;
        if (v.size() & 1) t = v.back();
        else t = -1;
        v = ask(a, b);
        if (~t) v.emplace_back(t);
    }
    return v[0];
}
```

### $52$ 分

看到限制查询次数为 $1099944>999999$，因此考虑用比较次数来换操作次数。考虑设置一个阈值 $p$，若序列的元素数量小于阈值 $p$ 则一遍暴力操作扫描，否则分治。操作次数可以做到 $13$ 次。

```cpp
int richest(int n, int t, int s) {
    std::vector<int> v;
    for (int i = 0; i < n; ++i)
        v.emplace_back(i);
    if (t == 20) {
        while (v.size() > 400) {
            std::vector<int> a, b;
            for (int j = 1; j < v.size(); j += 2)
                a.emplace_back(v[j - 1]), b.emplace_back(v[j]);
            int t;
            if (v.size() & 1) t = v.back();
            else t = -1;
            v = ask(a, b);
            if (~t) v.emplace_back(t);
        }
        if (v.size() == 1)
            return v[0];
        else {
            std::vector<int> a, b;
            for (int i = 0; i < v.size(); ++i)
                for (int j = i + 1; j < v.size(); ++j)
                    a.emplace_back(v[i]), b.emplace_back(v[j]);
            std::vector<int> c = ask(a, b);
            for (int i = 0; i < 2000100; ++i)
                box[i] = 0;
            for (auto &val : c)
                ++box[val];
            for (int i = 0; i < v.size(); ++i)
                if (box[v[i]] >= v.size() - 1) return v[i];
            return -1;
        }
    } else {
        std::vector<int> a, b;
        for (int i = 0; i < n; ++i)
            for (int j = i + 1; j < n; ++j)
                a.emplace_back(i), b.emplace_back(j);
        std::vector<int> c = ask(a, b);
        for (int i = 0; i < 200100; ++i)
            box[i] = 0;
        for (auto &val : c)
            ++box[val];
        for (int i = 0; i < n; ++i)
            if (box[i] >= n - 1) return i;
        return -1;
    }
}

```

### $100$ 分

其实分治序列，并不一定要将序列分治为两个部分，更不需要让分治出来的部分大小完全相等（但是为了让操作次数最小，需要让每一个部分的大小尽量的平均）。考虑每一次让序列分为 $p$ 个组，然后这些组每一次合并。因为最多是操作 $8$ 次因此考虑选出 $8$ 个不同的 $p$ 值。问题转变为如何选择这些 $p$ 值。

这 $8$ 个 $p$ 值可以手算，也可以写点奇奇怪怪的搜索。因为没有什么时间限制所以怎么跑都没事。然后最终算出来就是 $p=\lbrace2,2,2,2,3,6,19,183\rbrace$。

然后就是怎么合并信息。（这个就不用我说了吧）。

最后放一下混乱不堪的代码：

```cpp
int richest(int n, int t, int s) {
    std::vector<int> v;
    for (int i = 0; i < n; ++i)
        v.emplace_back(i);
    if (t == 20) {
        for (int i = 0; i < 8; ++i) {
            std::vector<int> a, b;
            for (int j = 0; j < v.size(); ++j)
                for (int k = j % p[i]; k < j; k += p[i])
                    if (j != k) {
                        a.emplace_back(v[j]);
                        b.emplace_back(v[k]);
                    }
            std::vector<int> c = ask(a, b);
            for (int j = 0; j < c.size(); ++j)
                if (a[j] == c[j])
                    box[b[j]] = 1;
                else
                    box[a[j]] = 1;
            std::vector<int> tmp;
            for (int j = 0; j < v.size(); ++j)
                if (!box[v[j]])
                    tmp.emplace_back(v[j]);
            v.swap(tmp);
            for (int j = 0; j < c.size(); ++j)
                box[a[j]] = box[b[j]] = 0;
        }
        // for (int i = 0; i < 8; ++i) {
        //     std::vector<int> a, b;
        //     for (int j = 1; j < v.size(); j += 2)
        //         a.emplace_back(v[j - 1]), b.emplace_back(v[j]);
        //     int t;
        //     if (v.size() & 1) t = v.back();
        //     else t = -1;
        //     v = ask(a, b);
        //     if (~t) v.emplace_back(t);
        // }
        // for (int i = 0; i < 8; ++i) {
        //     std::vector<int> a, b, c;
        //     for (int j = 2; j < v.size(); j += 3)
        //         a.emplace_back(v[j - 2]), b.emplace_back(v[j - 1]), c.emplace_back(v[j]);
        //     int t1 = -1, t2 = -1;
        //     if (v.size() % 3 == 2)
        //         t1 = v[v.size() - 2], t2 = v[v.size() - 1];
        //     else if (v.size() % 3 == 1)
        //         t1 = v[v.size() - 1];
        //     v = ask(ask(a, b), c);
        //     if (~t1)
        //         v.emplace_back(t1);
        //     if (~t2)
        //         v.emplace_back(t2);
        // }
        // printf("qwq %zd\n", v.size());
        return v[0];
        // if (v.size() == 1)
        //     return v[0];
        // else {
        //     std::vector<int> a, b;
        //     for (int i = 0; i < v.size(); ++i)
        //         for (int j = i + 1; j < v.size(); ++j)
        //             a.emplace_back(v[i]), b.emplace_back(v[j]);
        //     std::vector<int> c = ask(a, b);
        //     for (int i = 0; i < 2000100; ++i)
        //         box[i] = 0;
        //     for (auto &val : c)
        //         ++box[val];
        //     for (int i = 0; i < v.size(); ++i)
        //         if (box[v[i]] >= v.size() - 1) return v[i];
        //     return -1;
        // }
    } else {
        std::vector<int> a, b;
        for (int i = 0; i < n; ++i)
            for (int j = i + 1; j < n; ++j)
                a.emplace_back(i), b.emplace_back(j);
        std::vector<int> c = ask(a, b);
        for (int i = 0; i < 200100; ++i)
            box[i] = 0;
        for (auto &val : c)
            ++box[val];
        for (int i = 0; i < n; ++i)
            if (box[i] >= n - 1) return i;
        return -1;
    }
}

```
