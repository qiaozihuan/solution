[题目传送门](https://www.luogu.com.cn/problem/P3162)

先考虑已确定每种零件的生产车间的情况。

记组装车间为 $x$，第 $i$ 种零件选择的车间为 $p_i$，那么有

$$
\begin{aligned}
ans&=\sum_{i=1}^n(x-p_i)^2\\
&=nx^2-\left(2\sum_{i=1}^np_i\right)x+\sum_{i=1}^np_i^2
\end{aligned}
$$

因为 $n>0$，开口向上，所以当 $x=\frac{\sum_{i=1}^np_i}{n}$ 时取到最小。

现在只需求出一个最优的 $p$。

先令 $p$ 为所有零件最小的车间，考虑逐步更换数组 $p$。定义 $(i,a,b)(a<b)$ 表示将 $p_i$ 从 $a$ 改为 $b$，通过邻项交换法来决定更换顺序。

假设先执行 $(i,a,b)$ 后执行 $(j,a^\prime,b^\prime)$ 没有取到最优解，说明：

+ 因为 $a$ 在最优解中二 $b$ 不在，说明最优的 $x<\frac{a+b}2$。否则保持 $x$ 不变，将 $a$ 换成 $b$ 会使答案更小。

+ 同理，得到最优的 $x>\frac{a^\prime,b^\prime}2$。

综上，有 $a+b>a^\prime+b^\prime$。所以只要按 $a+b$ 从小到大执行上述更换，就不会出现上述情况。

初步考虑认为这样的 $(i,a,b)$ 对可能有 $n^2$ 种。但实际上对于同一个 $a$，只有最小的 $b$ 才会参与更换，所以只有 $n$ 对。

具体来讲，只需要对同一个零件相邻的生产车间对考虑即可。

时间复杂度 $O(n\log n)$。瓶颈在排序。

实现上可以实时维护 $\sum p_i,\sum p_i^2$ 更新答案。

代码如下：

``` c++
struct Node{
    int id, old, now;
}tmp[N];

int n, m, tot, pos[N];
ll sum, sqrsum;
ld ans, anspos;
vector<int> vec[N];

signed main()
{
    SetIO();
    cin >> n >> m;
    for (int i = 1, x, p; i <= m; i++)
        cin >> x >> p, vec[p].eb(x);
    for (int i = 1; i <= n; i++)
    {
        pos[i] = vec[i][0];
        for (int j = 1; j < vec[i].size(); j++)
            tmp[++tot] = Node{i, vec[i][j - 1], vec[i][j]};
    }
    sort(tmp + 1, tmp + tot + 1, [](Node x, Node y){return x.old + x.now < y.old + y.now;});
    for (int i = 1; i <= n; i++)
    {
        sum += pos[i];
        sqrsum += 1ll * pos[i] * pos[i];
    }
    ans = sqrsum - (ld)sum * sum / n, anspos = (ld)sum / n;
    for (int i = 1; i <= tot; i++)
    {
        sum -= pos[tmp[i].id];
        sqrsum -= 1ll * pos[tmp[i].id] * pos[tmp[i].id];
        pos[tmp[i].id] = tmp[i].now;
        sum += pos[tmp[i].id];
        sqrsum += 1ll * pos[tmp[i].id] * pos[tmp[i].id];
        ld res = sqrsum - (ld)sum * sum / n;
        if (Cmp(res, ans) < 0)
        {
            ans = res;
            anspos = (ld)sum / n;
        }
    }
    cout << fixed << setprecision(4) << anspos;
    return 0;
}
```
