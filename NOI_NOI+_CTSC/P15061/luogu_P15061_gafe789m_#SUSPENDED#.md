感觉不配紫（？

注意到树的形态是一个满二叉树，所以考虑从这里入手。

先询问 $(1,1),(2,1),\ldots,(n,1)$，这样得到的信息：

+ 根结点的 $f$ 值被统计了两次。
+ 叶子结点的 $f$ 值被统计了一次。
+ 其余结点的 $f$ 值被统计了三次。

这个“其余结点”的信息是不好求的，所以考虑分别计算出根结点的 $f$ 值和叶子结点的 $f$ 值的和。

### 1. 处理根结点信息

考虑根结点在 $h$ 层的满二叉树中的性质。容易注意到根结点是该二叉树的唯一重心，进而可以发现树上距离根结点最远的结点，这个距离是 $h-1$，在树上所有结点中为严格最小值。

发现询问 $(1,h),(2,h),\ldots,(n,h)$ 这样的信息对求答案没有什么帮助（会有结点的值被统计多次），因此考虑去询问 $(1,h+1),(2,h+1),\ldots,(n,h+1)$，这样得到的信息中除了根结点和其两个儿子结点这三个结点（$=0$）以外其他结点的询问得到的答案均 $>0$。此时只需要确定三个结点中谁是根结点谁是两个儿子结点。此时再对这三个点询问 $(i,h)$ 信息，则得到答案为 $0$ 的点即为根结点，另外两个点即为根结点的两个叶子。

但是现在仍然不知道根结点的 $f$ 值具体是多少。记根结点的编号为 $rt$，两个儿子结点的编号分别为 $l,r$，那么简单容斥可得 $2f_{rt}$ 的值就是询问 $(l,1)$ 的答案加上询问 $(r,1)$ 的答案减去询问 $(rt,2)$ 的答案。

### 2. 处理叶子结点信息

有一个简单的想法是：在 $1$ 中知道根结点的编号之后直接询问 $(rt,h-1)$ 即可得到所有叶子结点的 $f$ 值的和。但是这样 $rt$ 结点会被询问 $5$ 次，无法通过。

考虑换一个方式：询问 $(l,h)$ 和 $(r,h)$，答案即为两次询问的和（恰好覆盖了所有的叶子结点）。而 $(l,h)$ 和 $(r,h)$ 之前已经询问过了可以直接信息复用，所以此时结点最多询问次数为 $4$ 次可以通过。

```cpp line-numbers
long long ask(int u, int d);

long long qwq[1048576];

long long solve(int subtask, int h)
{
    long long sum = 0;
    for (int i = 1; i < (1 << h); ++i)
        sum += (qwq[i] = ask(i, 1));
    vector<int> v, rnd((1 << h) - 1);
    iota(rnd.begin(), rnd.end(), 1);
    srand(time(0));
    random_shuffle(rnd.begin(), rnd.end());
    int last = rnd.back();
    rnd.pop_back();
    for (int &i : rnd)
        if (!ask(i, h + 1))
        {
            v.emplace_back(i);
            if (v.size() == 3)
                break;
        }
    if (v.size() < 3)
        v.emplace_back(last);
    int root = -1;
    vector<long long> leaf, vv;
    for (int &i : v)
    {
        long long o;
        if (!(o = ask(i, h)))
            root = i;
        else
            leaf.emplace_back(i);
        vv.emplace_back(o);
    }
    assert(~root && leaf.size() == 2 && v.size() == 3);
    long long rsum = qwq[leaf[0]] + qwq[leaf[1]] - ask(root, 2);
    long long lsum = vv[0] + vv[1] + vv[2];
    return (sum + lsum + lsum + rsum / 2) / 3;
}
```
