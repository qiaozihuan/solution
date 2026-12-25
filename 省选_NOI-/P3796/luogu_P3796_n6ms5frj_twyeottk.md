### 前言

因为简单版和模板都交不了题解，今天刚学了 AC 自动机，来给在座的各位讲一讲。

首先如果您没有学过 KMP 和 Trie 字典树，建议还是先看一下，这里只要求掌握 KMP 的思想即可，不用太熟练。

因为我在最开始学习 AC 自动机的时候对 KMP 的理解也不是很深，所以对于这个算法也是有所畏惧的，但是稍微深入一点，你会发现他实际上没有你想象的那么难，个人感觉甚至还没有 KMP 难吧。

最后，如果想学好 AC 自动机，就请先放下 KMP，理解好 Trie，专心阅读。这样或许对你更有帮助！

### AC 自动机的应用场景

给出 $N$ 个模式串和 $1$ 个文本串，求每个模式串在文本串中出现的次数，或者是是否出现。

### AC 自动机


:::info[朴素方案]

我们将 $N$ 个模式串构建成一棵 Trie 树，有 $3$ 个模式串 `SHD`，`SD`，`HD`，$1$ 个文本串 `SHDHDS`，如下：

![](https://cdn.luogu.com.cn/upload/image_hosting/7qq5w2cb.png)

蓝色的点表示这里为一个模式串的**末尾**，黄色的点是根节点。

那么这张图也就是以 $3$ 个模式串 `SHD`，`SD`，`HD` 构建的字典树。

那我们该如何查询呢？显然有一个最简单的办法，就是根据文本串的内容，每次到字典树中去找当前节点有没有对应的子节点，没有就回到根节点即可。

比如我们现在有一个文本串 `SHDHDS`，那么我们的模拟过程如下：

- 根节点出发，文本第 $1$ 位 `S`：根节点有子节点 `S` → 移动到 `S`。

- 文本第 $2$ 位 `H`：`S` 节点有子节点 `H` → 移动到 `H`。

- 文本第 $3$ 位 `D`：`H` 节点有子节点 `D` → 移动到 `D`。

- `D` 是蓝色点（模式串末尾），匹配到模式串 `SHD`。

- 文本第 $4$ 位 `H`：当前节点是 `D`，查看是否有子节点 `H`。没有 `H` 子节点 → 回到根节点。
根节点是否有 `H` 子节点？

- 有 `H` → 移动到 `H`。

- 文本第 $5$ 位 `D`：当前节点是 `H`，查看是否有子节点 `D`。

- 有 → 移动到 `D`。

- `D` 是蓝色点 → 匹配到模式串 `HD`。

- 文本第 $6$ 位 `S`：当前节点是 `D`，查看是否有子节点 `S`。

- 没有 → 回到根节点。

- 根节点是否有 `S` 子节点？

- 有 → 移动到 `S`。

- 文本串结束 → 当前节点不是末尾，不匹配新模式。

我们发现这样的匹配效率太慢了，假设我们的文本串长度为 $L_0$，最长模式串长度为 $L_1$，那我们的时间复杂度就是 $O(L_0 \times L_1)$。

我们到了每一个节点都有两种情况，一种是回到起点，一种是继续走，如果每次回到起点，那我们就有最坏情况，在每个字符上你可能沿 Trie 走到某个节点再回退 → 每个字符的操作量可能与 Trie 的高度相关。又因为 Trie 的高度不超过 $L_1$，所以 $L_0$ 次操作复杂度都是 $L_1$，最劣复杂度就是 $O(L_0 \times L_1)$。
::::

那我们该怎么优化呢？这时候我们想到了 KMP，KMP 使用了回退指针加速了匹配，那我们也可以尝试使用回退指针加速 AC 自动机的匹配啊！所以，难道要在树上做一遍 KMP 吗？

不，实际上没有那么麻烦，因为我们时间复杂度的瓶颈在于每次回到根节点，但是因为我们已经有一个基础了。假设当前我们找到的点是 $u$，因为我们希望它可以继续匹配，也就是把当前的搜索区间（例如 `SHD`）的左端点右移，也就是变成 `SHD` 的后缀区间（例如 `HD`），所以我们要找到的就是一个点 $v$，满足 **$v$ 到根节点的路径是 $u$ 到根节点路径的后缀**。看图，如果图中最左侧的 `D` 点是 $u$ 的话，最右侧 `D` 点就是 $v$。

![](https://cdn.luogu.com.cn/upload/image_hosting/7qq5w2cb.png)

这就是我们的失败指针 fail。

总结一下，fail 指针就是每个节点的“备选回退节点”，它指向当前节点匹配失败时，应该跳到的下一个节点，让我们避免每次都回到根节点。

- 根节点的 fail 指向自己（或者空指针）

- 根节点的直接子节点 fail 指向根

- 其他节点 fail 指向**它最长的、也是已有的前缀的节点**。

对于第三层及更深的节点，我们需要为每个节点找到一个合适的 fail 指针。设当前节点为 $u$，它的父节点为 $fa[u]$，父节点到当前节点的边字符为 $ch$。我们知道，$fa[u]$ 的 fail 指针指向的节点（记作 $f = fail[fa[u]]$）所对应的路径，是 $fa[u]$ 的路径的一个最长后缀。因此，如果我们在这两条路径的末尾都再加上字符 $ch$，那么这两条路径的关系仍然保持“后缀”关系。于是我们只需检查：$f$ 是否存在一个子节点是字符 $ch$。

- 若存在，那么 $u$ 的 fail 指针就可以直接指向这个子节点。

- 若不存在，就沿着 $f$ 的 fail 指针继续往上跳：$f = fail[f]$。

因为新的 $f$ 所代表的路径依然是前一个 $f$ 的后缀，所以这样的跳转仍然符合后缀性质。一直重复这一过程，直到找到合适的节点，或者跳到根节点为止。如果最终仍然没有找到能匹配的子节点，则 $u$ 的 fail 指向根节点。

上面的话可能有点复杂，结合图看吧，这里给出求 `D` 点的完整过程，其中：

- **红色结点**：已经求出 fail 指针的节点。

- **黄色节点**：根节点。

- **绿色箭头**：fail 指针指向方向。

- **橙色箭头**：求出当前 fail 指针找到的父节点和父节点 fail 指针的对应子节点。

![](https://cdn.luogu.com.cn/upload/image_hosting/xea42cpj.png)

根节点的子节点的 fail 指针一定是根节点。

![](https://cdn.luogu.com.cn/upload/image_hosting/u2c1ar7g.png)

先找到父节点 `S`，`S` 的 fail 指针是根节点，根节点下有 `H`，所以 `H` 的 fail 指针是另外一边的 `H`。

![](https://cdn.luogu.com.cn/upload/image_hosting/wo24gs3i.png)

同理如上。

所以，我们如果要得出某个点的 fail 指针，那么我们就要知道他的父节点的 fail 指针，这个过程可以使用 bfs 实现。

只不过在放 fail 指针构建代码之前，咱们先把结构体和建树说明一下，以免后面大家会有理解难度。

```cpp line-numbers
struct Node {
    unordered_map<char,int> nxt; // 子节点
    int fail=0; // fail 指针
    vector<int> out; // 以当前节点为结尾的模式串 id
};

vector<Node> tr;

/****
初始化：
tr.emplace_back();
****/

void insert(string s,int id) {
    int u=0; // 当前找到的点，从根节点开始
    for (char ch:s) {
        if (!tr[u].nxt.count(ch)) { // 没有这个结点就新建
            tr[u].nxt[ch]=tr.size(); // 因为下标最大值比容量小一，所以使用容量就是下标最大值加一，相当于新开一个点
            tr.emplace_back();
        }
        u=tr[u].nxt[ch];
    }
    tr[u].out.push_back(id); // 要注意记录哦，不然就算找到这个点也不会更新答案
}
```

fail 指针构建的实现：

```cpp line-numbers
void build() {
    queue<int> q;
    for (auto [ch,nxt]:tr[0].nxt) {
        tr[nxt].fail=0;
        q.push(nxt);
    }
    while (!q.empty()) {
        int u=q.front(); q.pop();
        for (auto [ch,v]:tr[u].nxt) {
            int f=tr[u].fail;
            while (f && !tr[f].nxt.count(ch)) f=tr[f].fail; // 找到第一个合法的可以跳跃的点
            if (tr[f].nxt.count(ch)) f=tr[f].nxt[ch];
            tr[v].fail=f; // 直接记录这个点，跟并查集一样，可以让下次跳的更快
            q.push(v);
        }
    }
}
```

那我们回到最初的目的，找出每个模式串出现的次数，很简单。

我们一位一位的匹配，如果当前点有对应的子节点，那就直接进入，如果没有，就跳到 fail 指针即可。

我们还是按照 `SHDHDS` 为例，放个 GIF 图方便大家理解一下。

![](https://i.meee.com.tw/k9UFgGH.gif)

接下来就是出现次数记录的代码：

```cpp line-numbers
vector<int> count(string p,int m) {
    vector<int> cnt(m,0);
    int u=0;
    for (char ch:p) {
        while (u && !tr[u].nxt.count(ch)) {
            u=tr[u].fail;
        } // 还是要先找到第一个合法的点开始
        if (tr[u].nxt.count(ch)) {
            u=tr[u].nxt[ch];
        }

        for (int id:tr[u].out) {
            cnt[id]++; // 遍历到当前点，说明文本串中出现了一次当前点结尾的模式串
        }
    }
    return cnt;
}    
```

所以，最基础的模板就出来啦，放一下封装好的代码，可以直接食用。

```cpp line-numbers
struct ACor {
public:
    struct Node {
        unordered_map<char,int> nxt;
        int fail=0;
        vector<int> out;
    };

    vector<Node> tr;

    ACor() {
        tr.emplace_back();
    }

    void insert(string s,int id) {
        int u=0;
        for (char ch:s) {
            if (!tr[u].nxt.count(ch)) {
                tr[u].nxt[ch]=tr.size();
                tr.emplace_back();
            }
            u=tr[u].nxt[ch];
        }
        tr[u].out.push_back(id);
    }

    void build() {
        queue<int> q;
        for (auto [ch,nxt]:tr[0].nxt) {
            tr[nxt].fail=0;
            q.push(nxt);
        }
        while (!q.empty()) {
            int u=q.front(); q.pop();
            for (auto [ch,v]:tr[u].nxt) {
                int f=tr[u].fail;
                while (f && !tr[f].nxt.count(ch)) {
                    f=tr[f].fail;
                }
                if (tr[f].nxt.count(ch))
                    f=tr[f].nxt[ch];
                tr[v].fail=f;

                for (int id:tr[f].out) {
                    tr[v].out.push_back(id);
                }

                q.push(v);
            }
        }
    }

    vector<pair<int,int>> match(string p) {
        vector<pair<int,int>> ans;
        int u=0;
        for (int i=0;i<p.size();i++) {
            char ch=p[i];
            while (u && !tr[u].nxt.count(ch)) {
                u=tr[u].fail;
            }
            if (tr[u].nxt.count(ch)) {
                u=tr[u].nxt[ch];
            }

            for (int id:tr[u].out) {
                ans.emplace_back(i,id);
            }
        }
        return ans;
    }

    vector<int> count(string p,int m) {
        vector<int> cnt(m,0);
        int u=0;
        for (char ch:p) {
            while (u && !tr[u].nxt.count(ch)) {
                u=tr[u].fail;
            }
            if (tr[u].nxt.count(ch)) {
                u=tr[u].nxt[ch];
            }

            for (int id:tr[u].out) {
                cnt[id]++;
            }
        }
        return cnt;
    }    
};  
```
