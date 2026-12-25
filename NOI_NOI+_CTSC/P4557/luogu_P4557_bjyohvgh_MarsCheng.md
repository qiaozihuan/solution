# 闵可夫斯基和

## 前言

众所周知这道题是闵可夫斯基和的板子题。

~~众所周知黑题是不可能没有前置知识的~~，所以请大家先学完凸包再来，可以看二维凸包板子题解区大佬的神文[数论小白都能看懂的平面凸包详解 - 洛谷专栏 (luogu.com.cn)](https://www.luogu.com.cn/article/td3ah746)。

## 概述

顾名思义，闵可夫斯基和是一个和，准确来说是两个图形的和。

图形怎么能相加呢？其实确实不好加，但是两个向量是可以加的，图形是由点组成的，把点看作一个向量，再两两相加，得到一个新的点集，这个点集构成的图形就是两个图形的闵可夫斯基和。

形式化的，闵可夫斯基和的定义是这样，其中 A 代表图形 A 的点集，B 代表图形 B 的点集，C 代表两个图形的闵可夫斯基和的点集：

$$
C = \{a + b ~\vert~ a \in A, b \in B\}
$$

光说可能不是很直观，下面放一个图，对于这两个图形：

![](https://cdn.luogu.com.cn/upload/image_hosting/49d5qofe.png)

图片源于 OI-Wiki，侵删，开源精神万岁！

它们的闵可夫斯基和长这样：

![](https://cdn.luogu.com.cn/upload/image_hosting/msy55e1i.png)

好了相信大家已经知道什么是闵可夫斯基和了，那么闵可夫斯基和要怎么求呢？

## 闵可夫斯基和的求法

我们现在只关心凸包的闵可夫斯基和，因为做这题只需要求凸包的闵可夫斯基和。

通过瞪眼法不难发现，两个凸包的闵可夫斯基和也是一个凸包，并且闵可夫斯基和的边集是两个凸包的边集并起来。所以我们把两凸包的边丢到一起，按极角排序后依次连接，就是两个凸包的闵可夫斯基和了。

乍一看貌似要 $\mathcal{O}(n \log n)$ 排序，但是实际上我们求完凸包后，它的边本身就是按极角排序的，于是可以直接用归并排序，是 $\mathcal{O}(n)$ 的，但注意这样求的话可能有三点共线的情况，再跑一次凸包就解决了（虽然貌似这还是 $\mathcal{O}(n \log n)$......）

## 具体应用

我们回来看题，显然两个部落的领土都可以看作是凸包，把第一个部落凸包称为 $A$，第二个部落的称为 $B$，将移动向量称为 $w$ 那么移动后会爆发冲突相当于：

$$
A = B + w
$$
当然这个式子不是特别严谨，需要感性理解一下。$B + w$ 就相当于把 $B$ 按 $w$ 移动后的图形，而这个等号意味着两个图形相互重叠。

~~十分抽象？没事，还有更抽象的。~~ 我们对这个“等式”移一下项，变成这样：

$$
A - B = w
$$

发现我们试图对两个凸包做减法！众所周知减一个东西等于加上它的相反数，所以可以把式子写成这样：

$$
A + (-B) = w
$$
图形间的加法！闵可夫斯基和！但是这个 $-B$ 又是什么鬼东西？？我们考虑到我们在定义闵可夫斯基和的时候是把每个点分别相加，那我们可以类似的定义这个$-B$，也就是把每个点 $(x, y)$ 变成 $(-x,-y)$。然后这个等于号又怎样定义呢？我们可以考虑把这个向量看成一个点，那等于自然就是看这个点是否在图形中了。

所以说，我们把 $B$ 中的每一个点 $(x, y)$ 都变成 $(-x,-y)$ 后，算出其与 A 的闵可夫斯基和，每一次询问判断一下询问的向量的末端是否在闵可夫斯基和里面就可以了。

以上内容显然十分抽象，大家继续感性理解一下。

### 判断点是否在凸包内

大部分题解都对这个讲的比较模糊，这里来完善一下。

先来看一张图：

![](https://cdn.luogu.com.cn/upload/image_hosting/921qfjs7.png)

画的比较抽象，将就看吧。

显然蓝点和红点在凸包外，而绿点在凸包内，以紫点为原点向各点连线。不难发现如果点在凸包外，它的连线要么与凸包有交点（原点不算），要么在黄线的外面。在黄线的外面是好判断的（用叉乘），但是怎么判断有无交点呢？再看一张图：

![](https://cdn.luogu.com.cn/upload/image_hosting/afo1otf4.png)

在这张图中红线上有两个点，红点在凸包外，绿点在凸包内，我们找到红线顺时针方向上第一个点（这可以二分找），对红绿两点连边，发现这两条线一个在橙边上面，一个在下面，使用叉乘判断一下。结合上面我们可以 $\mathcal{O}(\log n)$ 判断一个点在凸包内还是凸包外。

最终的时间复杂都就是 $\mathcal{O}(n \log n + q \log n)$。

## 代码实现

```cpp
#include <bits/stdc++.h>

const int N = 1e5 + 7;

int n, m, q, cac, cbc, pcnt;
struct Vec {
    long long x, y;	// 不开 long long 的话你懂的
    // 向量加法
    Vec operator+(const Vec& v) const {
        return {x + v.x, y + v.y};
    }
    // 向量减法
    Vec operator-(const Vec& v) const {
        return {x - v.x, y - v.y};
    }
    // 叉乘
    long long operator*(const Vec& v) const {
        return x * v.y - y * v.x;
    }
    // 向量模长
    long long len() const {
        return x * x + y * y;
    }
};
Vec a[N], b[N];			// 题目给出的点
Vec ca[N], cb[N];		// 求的凸包
Vec ea[N], eb[N];		// 凸包上的边
Vec p[N * 2], pv[N * 2]; // 闵可夫斯基和及重求一遍凸包的图形
Vec o;					// 即上文图中的紫点，用作原点
Vec off;				// 输入的移动向量

// 求凸包，从 a 中读点，答案存到 st 中，返回凸包点数
int convex(Vec* a, Vec* st, int n) {
    for (int i = 2; i <= n; i++)
        if (a[i].y < a[1].y || (a[i].y == a[1].y && a[i].x < a[1].x))
            std::swap(a[i], a[1]);
    std::sort(a + 2, a + n + 1, [&](const Vec& u, const Vec& v) {
        //　小心这里也要开 long long （我在这卡了2个多小时．．．）
        long long cr = (u - a[1]) * (v - a[1]);
        if (cr > 0)
            return true;
        if (cr == 0 && (u - a[1]).len() < (v - a[1]).len())
            return true;
        return false;
    });
    int tp = 1;
    st[tp] = a[1];
    for (int i = 2; i <= n; i++) {
        while (tp >= 2 && ((st[tp] - st[tp - 1]) * (a[i] - st[tp - 1])) <= 0)
            tp--;
        st[++tp] = a[i];
    }
    return tp;
}
// 求闵可夫斯基和
void minkowski() {
    // 求出两个凸包的边
    for (int i = 1; i < cac; i++)
        ea[i] = ca[i + 1] - ca[i];
    ea[cac] = ca[1] - ca[cac];

    for (int i = 1; i < cbc; i++)
        eb[i] = cb[i + 1] - cb[i];
    eb[cbc] = cb[1] - cb[cbc];

    // 使用归并排序（这里调试的时候一气之下把所有压行去掉了，从结果来看貌似可读性更强一些）
    int p1 = 1, p2 = 1;
    p[pcnt = 1] = ca[1] + cb[1];	// 两个凸包的最下面的点一定在闵可夫斯基和中，作为起始点
    while (p1 <= cac && p2 <= cbc) {
        pcnt++;
        if ((ea[p1] * eb[p2]) > 0) {	// 加入极角更小的边
            p[pcnt] = p[pcnt - 1] + ea[p1];
            p1++;
        } else {
            p[pcnt] = p[pcnt - 1] + eb[p2];
            p2++;
        }
    }
    // 有剩余的边也要加进来
    while (p1 <= cac) {
        pcnt++;
        p[pcnt] = p[pcnt - 1] + ea[p1];
        p1++;
    }
    while (p2 <= cbc) {
        pcnt++;
        p[pcnt] = p[pcnt - 1] + eb[p2];
        p2++;
    }
    pcnt = convex(p, pv, pcnt);	// 对求出的图形再求一遍凸包
    // 记录一下原点（即上图紫点），并把这个点平移到原点
    o = pv[1];
    for (int i = 1; i <= pcnt; i++)
        pv[i] = pv[i] - o;
}
// lower_bound 使用自定义比较函数时返回第一个使 cmp 返回 false 的点， 传进去的点永远是第二个参数
bool cmp(Vec u, Vec v) {
    long long cr = u * v;
    if (cr > 0)
        return true; // 如果在点的顺时针方向就返回 true
    if (cr == 0 && u.len() < v.len())
        return true;
    return false;	// 于是 lower_bound 返回第一个在点顺时针方向的点
}
bool check(Vec v) {	//　这个地方细节很多，我也不大确定我写的对不对（反正 hack 数据过了），欢迎大佬 hack
    // 先判断一下是不是在上图黄线的外面
    if (v * pv[2] > 0 || (pv[pcnt] * v) > 0 ||
        (v * pv[2] == 0 && pv[2].len() < v.len()) || 	// 如果出现共线的情况判断一下长度
        (pv[pcnt] * v == 0 && pv[pcnt].len() < v.len()))
        return false;
    int ps = std::lower_bound(pv + 2, pv + pcnt + 1, v, cmp) - pv - 1;	// 这里有一个 -1
    Vec v1 = v - pv[ps], v2 = pv[ps % pcnt + 1] - pv[ps];	// v1 对应上面的红/绿边，v2 对应上面橙边
    return (v1 * v2) <= 0;	// 再用叉乘判断一下方向
}

int main() {
    scanf("%d%d%d", &n, &m, &q);
    for (int i = 1; i <= n; i++)
        scanf("%lld%lld", &a[i].x, &a[i].y);
    for (int i = 1; i <= m; i++) {
        scanf("%lld%lld", &b[i].x, &b[i].y);
        b[i].x = -b[i].x, b[i].y = -b[i].y;		// 取反
    }
    cac = convex(a, ca, n), cbc = convex(b, cb, m);	// 算凸包
    minkowski();	// 算闵可夫斯基和
    while (q--) {
        scanf("%lld%lld", &off.x, &off.y);
        printf(check(off - o) ? "1" : "0");	// 由于上面的地方把闵可夫斯基和平移了一下，所以这里也要平移
    }
    return 0;
}
```
