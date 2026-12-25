[不会做这种题，是不是可以考虑退役了。](https://www.luogu.com.cn/article/rgl351av)

> 给定一棵有根树 $T$，根节点为 $1$，儿子之间区分顺序。
>
> 对上述树 $T$，定义一次变换为：
>
> - 同时考虑所有不为根的结点 $u$，如果 $u$ 不是其父亲最左的儿子，则把 $u$ 的父亲改为 $u$ 左侧的兄弟中最靠右的。
>
> 进行 $n$ 次操作，第 $i$ 次操作给定 $f_i$，新建一个标号为 $i+1$ 的节点作为 $f_i$ 最右侧的儿子。在每次操作结束后，回答如下问题：
>
> - 设对 $T$ 执行 $k$ 次变换后，再对 $T$ 执行一次变换其形态不变。求出 $k_{\min}$。
>
> $n \le 10^6$，1 秒，512 MB。

首先，一次变换的实质是将 $T$ 改为左儿子右兄弟表示法。进而不难发现如下结论：

**性质 1** 树 $T$ 在充分多次变换后，必然变成一条单链。$T$ 初次变为单链的时刻即为所求。

**性质 2** 树 $T$ 的先序遍历 DFS 序不变。

这两个结论说明，$T$ 的最终形态是唯一确定的。

想象一个节点 $u$，它的左兄弟是 $x(u)$。在首次变换时，$u$ 的父亲变为 $x$，而在后续变换中，$x$ 的原子树展开成一条链。

根据性质 2，$u$ 必须落到 $x$ 子树的链底，$u$ 掉落的步数，恰好是 $x$ 原子树的大小。记 $\text{sz}_u$ 为子树大小，上述观察表明答案为
$$
\max_{u \in T} \text{sz}_{x(u)}
$$
进一步，我们只要维护右链的左子树作为 $x$。容易说明，其余左兄弟的子树一定被这些子树包含，从而不会成为答案。

![](https://cdn.luogu.com.cn/upload/image_hosting/nx7w3z40.png)

类比笛卡尔树地，使用单调栈维护右链，对新叶子的位置分类讨论：

- 若新叶子属于右链，则弹栈直到 $f_i$ 在栈顶，并将新节点入栈。对于原右链节点，可以暴力合并子树并更新答案，均摊复杂度线性。  
   ![](https://cdn.luogu.com.cn/upload/image_hosting/9y7xf90l.png)
- 若新叶子不属于右链，则找到其贡献的右链节点并更新答案。使用并查集维护代表元。  
  ![](https://cdn.luogu.com.cn/upload/image_hosting/efd7qwpw.png)


总复杂度 $O(n \alpha( n))$。

```cpp line-numbers
const int N = 1e6 + 5;
int n, fa[N], sz[N], ins[N];
vector<int> ch[N];
stack<int> st;
int find(int x) {return x == fa[x] ? x : fa[x] = find(fa[x]);}

void _main() {
    cin >> n, n++;
    iota(fa + 1, fa + n + 1, 1);
    st.emplace(1), ins[1] = true, sz[1] = 1;
    int res = 0;
    for (int i = 2, u; i <= n; i++) {
        cin >> u;
        if (ins[u]) {
            while (!st.empty() && st.top() != u) {
                int x = st.top(); st.pop(), ins[x] = false;
                sz[x] = 1;
                for (int y : ch[x]) sz[x] += sz[y], fa[y] = x;
                chkmax(res, sz[x]);
            }
            ch[u].emplace_back(i);
            st.emplace(i), ins[i] = true, sz[i] = 1;
        } else {
            int r = find(u);
            chkmax(res, ++sz[r]), fa[i] = r;
        }
        cout << res << '\n';
    }
} 
```
