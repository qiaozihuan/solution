## 内向基环树

![](https://cdn.luogu.com.cn/upload/image_hosting/e4a1j1o3.webp)

题目给出的目标关系构成一片内向基环树森林。

对每棵基环树分别考虑即可。

## 最大死亡率

因为死人不能射击，所以逆着边的方向开枪一定比顺着边的方向开枪更优。

需要特判处理单独一个人的自环情况。（紧张导致的）

假设所有点都在环上，最优可以做到最后只有一个人存活。（如左图，按 $7,6,5,8$ 的顺序开枪可以做到只剩 $5$ 存活）

否则，最优情况下可以做到只有叶子存活。（如右图，按 $2,3,4,1$ 的顺序开枪可以做到只有 $4,1$ 存活）

为什么？

只考虑内向树时，按逆拓扑序开枪可以保证所有人都能开枪（即使“鞭尸”也算开枪），因此最后可以做到只有叶子存活。

而在存在环的情况下，最优可以做到只剩一人存活，且这个人可以是任意一个。

因此，只要整张图不全是环，环上就必然存在至少一个人可以被环外的人击杀。即先让这些环上的人开枪，最后变成一片内向树森林，再按逆拓扑序射击即可。

## 最小死亡率

最大死亡率对应逆拓扑序，那最小死亡率是不是就对应顺拓扑序呢？

先梳理一下已知条件：

1. 活着的人必然开枪。
2. 如果一个人开了枪，那么他的目标必然死亡。
3. 如果一个人死亡，总存在一种顺序，能在不影响其他射击的情况下让他的射击发生在他死亡之后，从而使他不开枪。

然后继续推导。

1. 入度为 $0$ 的点最后必然存活。
2. 入度为 $0$ 的点指向的点“必须死”。
3. 根据顺序不同，“必须死”的点可能开枪，也可能不开枪。
4. 尚未被归类、且被“必须死”的点指向的点“尽量活”。
5. 如果“尽量活”的点活着，就能稳定地少死一个人；而它开枪最多也只能多杀一个。因此让它活着肯定不劣，即“必须死”的点不开枪肯定不劣。
6. 尚未被归类、且被“尽量活”的点指向的点“尽量死”。
7. “尽量死”的点因为被“尽量活”的点指向，所以总存在一种最优情况使其死亡。
8. 尚未被归类、且只被“尽量死”的点指向的点“尽量活”。
9. 同第 5 条，“尽量死”的点不开枪肯定不劣。

按拓扑序重复以上过程，即可处理掉不在环上的部分。

![](https://cdn.luogu.com.cn/upload/image_hosting/p3rbadde.webp)

当环上存在“必须死”或“尽量死”的点时，因为它不开枪肯定不劣，所以可以断开它的出边，从而破环，转为非环的情况。

对于环上其余情况，我们只需要考虑环内成员之间的相互射击即可。按边的方向射击，可以做到一半（向下取整）成员存活。

## 实现

代码实现不难，但细节比较多，需要注意。

:::success[[Accepted](https://www.luogu.com.cn/record/302057721)]
```cpp
const int maxn = 1e6;
int rudu[maxn + 1];
int target[maxn + 1];
int n, mxdie, mndie;
bool die[maxn + 1]; // 必须死或者尽量死
bool vis[maxn + 1]; // 用于判断是否全环
int main()
{
    cin >> n;
    mxdie = mndie = n;
    for (int i = 1; i <= n; i++)
    {
        cin >> target[i];
        rudu[target[i]]++;
    }
    queue<int> q;
    for (int i = 1; i <= n; i++)
    {
        if (!rudu[i]) q.push(i), mxdie--, mndie--, vis[i] = 1;
    } // 不会被杀
    auto shoot = [&](int sl)
    {
        if (die[sl]) return; // 已经死了
        die[sl] = 1;
        vis[sl] = 1;
        int nxt = target[sl];
        // 只有 sl 死前射击，nxt 才会因此死亡
        vis[nxt] = 1;
        if (!--rudu[nxt]) q.push(nxt), mndie--; // 入度变为 0，可以活
    }; // 射击
    while (q.size())
    {
        int cur = q.front();
        q.pop();
        shoot(target[cur]);
    }
    for (int i = 1; i <= n; i++)
    { 
        if (!rudu[i] || die[i]) continue;
        int len = 0;
        bool flag = 0;
        int j = i;
        do
        {
            flag |= vis[j];
            len++;
            --rudu[target[j]];
            j = target[j];
        } while (j != i);
        if (len > 1 && !flag) mxdie--; // 不能全杀完
        mndie -= len >> 1;
    }
    cout << mndie << ' ' << mxdie;
	return 0;
}
```
:::

## 创作声明

本文遵循 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.zh-hans) 协议。

:::info[AI 使用声明]
本文创作过程中使用 AI 进行了一些校对。保证主体内容都由人工完成，且 AIGC 内容均经过人工核查。
:::

转载示例如下：

> ```py
> [原文](https://www.luogu.com.cn/article/epk9kwmv)作者为 [clx201022](https://www.luogu.com.cn/user/552688)，转载人保证会遵循 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.zh-hans) 协议：以适当的方式署名，不以盈利为目的进行转载，并以相同方式共享。
> ```
