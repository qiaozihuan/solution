先考虑如果返回的语言是 `Closer, Further, At the same distance, Not found, Found!` 怎么做：那么就是显然的二分：设现在确定了答案在矩形 $(x_1, y_1, x_2, y_2)$ 中，那么找到中心 $(x, y)$，依次询问 $(x, y), (x + 1, y), (x + 1, y + 1)$，考虑后两次的答案，就可以将 $x, y$ 的范围都变成原来的一半，注意 $x = 10^6$ 或  $y = 10^6$ 需要特判。操作次数 $3\left\lceil\log V\right\rceil$，其中 $V = 10^6$。

然后考虑怎么问出语言，我们考虑到这只是一个 $\frac{1}{4}$ 平面，所以 $(0, 0)$ 到所有点的距离一定是 $\ge (1, 1)$ 到该点的距离，只有这个点是 $(0, 1)$ 和 $(1, 0)$ 的时候取等。那么先问 $(0, 0)$ 再问 $(1, 1)$ 就可以得到 `Closer` 的语句 $c$，再问一遍 $(0, 0)$ 就得到 `Further` 的语句 $f$，如果返回的 $c = f$ 说明答案在 $(0, 1)$ 或 $(1, 0)$，直接问答案即可。

总操作次数 $3\left\lceil\log V\right\rceil + 3$，时间复杂度 $\mathcal{O}(\left\lceil\log V\right\rceil)$。
```cpp
namespace Loop1st {
string c, f;
string query(int x, int y) {
    if (x > N || y > N) return f;
    cout << x << ' ' << y << endl;
    string res; getline(cin, res);
    if (res.back() == '\r') res.pop_back();
    if (res.back() == '!') exit(0);
    return res;
}
void Main(int tc) {
    query(0, 0);
    c = query(1, 1); f = query(0, 0);
    if (c == f) query(0, 1), query(1, 0);
    int x1 = 0, y1 = 0, x2 = N, y2 = N;
    while (x1 < x2 || y1 < y2) {
        int x = (x1 + x2) >> 1, y = (y1 + y2) >> 1;
        query(x, y);
        string t1 = query(x + 1, y), t2 = query(x + 1, y + 1);
        if (x == N) t2 = query(x, y + 1);
        if (y == N) t1 = query(x + 1, y);
        if (t1 == c) x1 = x + 1;
        else x2 = x;
        if (t2 == c) y1 = y + 1;
        else y2 = y;
    }
    query(x1, y1);
}

}
```
