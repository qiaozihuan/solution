### Description

题目传送门：[P11147 「SFMOI Round I」Strange Dino Game](/problem/P11147)。

一道很好的模拟题，~~建议做完后去做猪国杀~~。

题目中给定了 Dino 游戏的地图，分别有两种障碍物：

+ $b$ 只飞鸟。
+ $c$ 株仙人掌。

**注意它们都是垂直于 $x$ 轴的线段，且都位于第一象限或 $x$ 轴上**。

我们可以操纵 Dino **跳跃**（当 Dino 在 $x$ 轴上）或者（沿着 $x$ 轴）**步行**。

尽量避开障碍物，**跳跃形如两段一次函数**。

将 Dino 视为一个点，当 Dino 与障碍重合时游戏结束，得分为此时 Dino 位置的 $x$ 坐标，求出 Dino 得分的最大值。

最大值可以为正无穷（`Dino!`）。

**注意线段可能退化成一个点。**

### Analysis

先找到可以起跳的区间。
> 
>将每一株仙人掌确定一个**保证不能起跳**的闭区间。
>
>令闭区间为 $\left[s_i,t_i\right]$，对于飞鸟，区间的数量可能在 $0\sim2$ 之间。
>
>对这些区间的**并集取补集**，就能得到可以起跳的区间。

给出结论：我们应当**让 Dino 在跳过仙人掌后尽量早地落地**，这样就可以做出更多的决策，显然这种方案是更优的。

按照上面的结论模拟即可，时间复杂度在 $\mathcal{O}{(n \log n)}$。

具体的来讲这个结论：

+ 我们将不能起跳的区间端点加入起跳决策点集合中，模拟起跳过程。
+ 在**落地点未被不能起跳区间覆盖**的情况下，起跳后若能成功落地，则将落地点加入起跳决策点集合中。

在模拟跳跃的过程中判断是否与障碍物相撞即可。

----

总的时间复杂度是 $\mathcal{O}{(n \log n)}$ 或者 $\mathcal{O}{(n \log^2 n)}$。

时限 $3s$，应该大概也许左右不用卡常（反正我没卡）。

特别注意一点，最后 $10$ 分特别恶心，卡精度，别用 `double`。

### Code

只给出主函数部分。


```cpp
int main()
{
    long long i, j, sum, t1, t2, _1, _2, T;
    scanf("%lld", &T);

    while (T--)
    {
        scanf("%lld %lld", &f, &h);
        scanf("%lld %lld", &n, &m);

        cnt = 0;
        for (i = 1; i <= n; ++i)
        {
            scanf("%lld %lld %lld", &b[i].x, &b[i].hr, &b[i].hl);

            if (b[i].hl > h)
                continue;

            b[i].hr = min(h, b[i].hr);

            s[++cnt] = func1(b[i].hl, b[i].x), s[++cnt] = func2(b[i].hl, b[i].x),
            s[++cnt] = func1(b[i].hr, b[i].x), s[++cnt] = func2(b[i].hr, b[i].x);
        }

        for (i = 1; i <= m; ++i)
        {
            scanf("%lld %lld", &c[i].x, &c[i].hr);
            c[i].hl = 0, c[i].hr = min(c[i].hr, h);

            s[++cnt] = func1(c[i].hl, c[i].x), s[++cnt] = func2(c[i].hl, c[i].x),
            s[++cnt] = func1(c[i].hr, c[i].x), s[++cnt] = func2(c[i].hr, c[i].x),
            s[++cnt] = (c[i].x * h) * 2ll;

            d[i] = (c[i].x * h) * 2ll;
        }

        sort(s + 1, s + cnt + 1);
        cnt = unique(s + 1, s + cnt + 1) - (s + 1);

        for (i = 1; i <= n; ++ i)
        {
            if (b[i].hl > h)
                continue;

            t1 = func1(b[i].hl, b[i].x), t2 = func1(b[i].hr, b[i].x);
            _1 = lower_bound(s + 1, s + cnt + 1, t1) - s;
            _2 = lower_bound(s + 1, s + cnt + 1, t2) - s;

            if (_1 > _2)
                swap(_1, _2);

            arr1[_1].push_back(b[i].x);
            arr2[_2].push_back(b[i].x);

            t1 = func2(b[i].hl, b[i].x), t2 = func2(b[i].hr, b[i].x);

            _1 = lower_bound(s + 1, s + cnt + 1, t1) - s;
            _2 = lower_bound(s + 1, s + cnt + 1, t2) - s;

            if (_1 > _2)
                swap(_1, _2);

            arr1[_1].push_back(b[i].x);
            arr2[_2].push_back(b[i].x);
        }

        for (i = 1; i <= m; ++i)
        {
            t1 = func1(c[i].hl, c[i].x), t2 = func1(c[i].hr, c[i].x);

            _1 = lower_bound(s + 1, s + cnt + 1, t1) - s;
            _2 = lower_bound(s + 1, s + cnt + 1, t2) - s;

            if (_1 > _2)
                swap(_1, _2);

            arr1[_1].push_back(c[i].x);
            arr2[_2].push_back(c[i].x);

            t1 = func2(c[i].hl, c[i].x), t2 = func2(c[i].hr, c[i].x);

            _1 = lower_bound(s + 1, s + cnt + 1, t1) - s;
            _2 = lower_bound(s + 1, s + cnt + 1, t2) - s;

            if (_1 > _2)
                swap(_1, _2);

            arr1[_1].push_back(c[i].x);
            arr2[_2].push_back(c[i].x);

            _1 = lower_bound(s + 1, s + cnt + 1, 2ll * c[i].x * h) - s;
            flag[_1] = 1;
        }

        sort(d + 1, d + m + 1);
        m = unique(d + 1, d + m + 1) - (d + 1);

        ans = sum = 0, vis[1] = minl[1] = 1, j = 1;

        for (i = 1; i <= m; ++i)
        {
            if (vis[i])
            {
                while (s[j] <= minl[i] && j <= cnt)
                {
                    for (auto t : arr1[j])
                    {
                        st.insert(t);
                        ++sum;
                    }

                    for (auto t : arr2[j])
                    {
                        it = st.find(t);
                        st.erase(it);
                        --sum;
                    }
                    ++j;
                }

                if (!sum)
                {
                    _1 = upper_bound(d + 1, d + m + 1, minl[i] + 4ll * f * h) - d;
                    if (!vis[_1])
                        vis[_1] = 1, minl[_1] = minl[i] + 4ll * f * h;
                }

                else
                {
                    it = st.begin();
                    ans = max(ans, (*it));
                }

                while ((!flag[j]) && j <= cnt)
                {
                    for (auto t : arr1[j])
                    {
                        st.insert(t);
                        ++sum;
                    }

                    for (auto t : arr2[j])
                    {
                        it = st.find(t);
                        st.erase(it);
                        --sum;
                    }

                    if (!sum)
                    {
                        _1 = upper_bound(d + 1, d + m + 1, s[j] + 1ll + 4ll * f * h) - d;
                        if (!vis[_1])
                            vis[_1] = 1, minl[_1] = s[j] + 1ll + 4ll * f * h;
                    }

                    else
                    {
                        it = st.begin();
                        ans = max(ans, (*it));
                    }

                    ++j;
                }

                for (auto t : arr1[j])
                {
                    st.insert(t);
                    ++sum;
                }

                for (auto t : arr2[j])
                {
                    it = st.find(t);
                    st.erase(it);
                    --sum;
                }
                ++j;
            }

            else
            {
                while ((!flag[j]) && j <= cnt)
                {
                    for (auto t : arr1[j])
                    {
                        st.insert(t);
                        ++sum;
                    }

                    for (auto t : arr2[j])
                    {
                        it = st.find(t);
                        st.erase(it);
                        --sum;
                    }

                    ++j;
                }

                for (auto t : arr1[j])
                {
                    st.insert(t);
                    ++sum;
                }

                for (auto t : arr2[j])
                {
                    it = st.find(t);
                    st.erase(it);
                    --sum;
                }

                ++j;
            }
        }

        for (i = m + 1; i >= 1; --i)
        {
            if (vis[i])
            {
                maxvis = i;
                break;
            }
        }

        if (maxvis == m + 1)
            printf("Dino!\n");

        else
        {
            ans = max(ans, d[maxvis] / (h * 2ll));
            printf("%lld\n", ans);
        }

        for (i = 1; i <= cnt; ++i)
        {
            s[i] = flag[i] = 0;
            arr1[i].clear();
            arr2[i].clear();
        }

        for (i = 1; i <= m + 1; ++i)
            d[i] = minl[i] = vis[i] = 0;

        st.clear();
    }
    return 0;
}
```
