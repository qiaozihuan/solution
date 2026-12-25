> 动态维护上凸壳周长，仅支持删除点以及查询操作。

类比 Andrew 静态求凸包的过程，这里采用平衡树按照横坐标排序维护上/下凸壳。这道题维护上凸壳，于是以上凸壳为例。

考虑插入新的点 $P$ 对凸壳的影响。如果该点被凸壳包含，无需操作。反之，设凸壳上横坐标在其之前的点为 $A$，之后点为 $B$。先向左后向右删掉不合法点：只要 $\overrightarrow{AP}\times \overrightarrow{AB}> 0$ 就一直删。

以上部分是简单的，具体可见 [CF70D Elegia 的题解](https://www.luogu.com.cn/article/sixo8f8b)，本题的周长维护注意以下几点：
- 对于要删除的 $A,B,C$ 中 $B$，应减去 $\vert AB\vert +\vert BC\vert$ 后加上 $\vert AC\vert$。
- 注意检查前后是否有点。
- 需要考虑特殊修改同一横坐标的点时带来的变化。

另外，该题中删除操作难以做到，可以考虑离线下来反过来做。

```cpp
ll cross (int x, int y, int a, int b) {
    return x * 1ll * b - y * 1ll * a;
}

bool intop (int x, int y) {
    auto suff = tp.lower_bound ({x, -1e9});
    if (suff == tp.end ()) return false;
    if (suff -> first == x) return y <= suff -> second;
    if (suff == tp.begin ()) return false;
    auto prev = suff; prev --;
    return cross (suff -> first - prev -> first, suff -> second - prev -> second, x - prev -> first, y - prev -> second) <= 0ll;
}

double dis (set < pair <int, int> > :: iterator x, set < pair <int, int> > :: iterator y) {
    double A = (y -> second - x -> second);
    double B = (y -> first - x -> first);
    return sqrt (A * A + B * B);
}

void modify (set < pair <int, int> > :: iterator a, set < pair <int, int> > :: iterator b, set < pair <int, int> > :: iterator c) {
    ans -= dis (a, b) + dis (b, c);
    ans += dis (a, c);
}

bool del_top (set < pair <int, int> > :: iterator it) {
    if (it == tp.begin ()) return false;
    auto jt = it, kt = it;
    -- jt; ++ kt;
    if (kt == tp.end ()) return false;
    if (cross (it -> first - jt -> first, it -> second - jt -> second, kt -> first - jt -> first, kt -> second - jt -> second) >= 0) 
        return modify (jt, it, kt), tp.erase (it), true;
    return false;
} 

void ins_top (int x, int y) {
    if (intop (x, y)) return ;
    auto it = tp.lower_bound ({x, -1e9});
    if (it != tp.end () && it -> first == x) {
        auto jt = it;  
        bool f1 = 0, f2 = 0;
        if (jt != tp.begin ()) {
            jt --;
            ans -= dis (jt, it);
            jt ++;
            f1 = 1;
        }
        if (++ jt != tp.end ()) {
            ans -= dis (jt, it);
            jt --;
            f2 = 1;
        }
        jt = it = tp.erase (it);
        if (f1 && f2) {
            auto kt = jt;
            jt --;
            ans += dis (kt, jt);
        }
    }
    tp.insert ({x, y});
    it = tp.find ({x, y});
    auto jt = it;
    if (it != tp.begin ()) {
        -- jt; ans += dis (jt, it);
        auto kt = it; kt ++; if (kt != tp.end ()) ans -= dis (jt, kt);
        while (del_top (jt ++)) jt --;
    }
    if (++ jt != tp.end ()) {
        ans += dis (it, jt);
        while (del_top (jt --)) jt ++;
    }
}
```
