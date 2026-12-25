搜 2-SAT 标签到这道题的，从看题到AC花了3个小时，不错的练习好题。

## 初见

首先不难读出给出的房屋构成了一棵树，很容易由此想到我们要求的是一个特殊的树上连通块。

想了想了似乎很难 dp 去解决。由于这题出现了很多“二元"的东西（一个房屋被选与否、一个颜色只有两个房屋等等），所以应景开想 2-SAT。

## 渐入

考虑 2-SAT，首先就要找到如何去定义状态变量。不难想到直接将某个房屋在不在连通块中作为状态变量。不妨设 $u_0$ 代表 $u$ 节点不在联通块中的状态， $u_1$ 代表其在的状态。

由此，不难立刻想到房屋颜色这一限制的转化：

> 同一颜色的房屋，只能有一个在连通块中 $\\ \Rightarrow$ $u$ 和 $v$ 有着相同颜色，则有 $u_0 \leftrightarrow v_1$ 和 $u_1 \leftrightarrow v_0$

那么联通性如何保证呢？如果按照树上问题的思路，一个节点不选就会使得选了它子树中除了自己的节点就不能选择外面的，选外面的就不能选子树里面的。但这样去尝试转化限制，无疑难以绕开“且”在命题中的限制，而且时间复杂度会超标。

## 深究

注意到每一个颜色都必须要有，且每一个颜色只会有两栋房屋，这启发我们可以直接枚举一个一定要选的房屋，然后使得所有被选的房屋都必须与这个房屋联通，这样就很容易维护了。

首先，一定要选的房屋可 $u$ 以直接使 $u_0$ 指向 $u_1$ 制造矛盾。

其次，保证每一个点到根的联通性，需要保证他返租路径上的每一个点都被选，也就是说这一限制可以转化为一个推出链条：

> 假设在以 $u$ 为根的树中， $v$ 是 $x$ 的父亲，那么一定有 $v_0 \rightarrow x_0$ 和 $x_1 \rightarrow v_1$

于是，我们将所有的限制转化完了，剩下来的就是模板内容了。

## AC代码

码量不算很大，思维难度也不是很高，个人认为难度在紫题中下位。

注意到这道题测试数据量非常大，但是 $n$ 总和却很小，所以尽量少使用 memset 初始化，否则会似得很惨。

```cpp
#include<iostream>

struct adjacencyList {
    int head[400005], from[800005], to[800005], next[800005], size;

    void insert(int from, int to) {
        size++;
        this -> from[size] = from, this -> to[size] = to;
        next[size] = head[from], head[from] = size;
    }

    void clear(int num) {
        size = 0;
        for (int i = 1; i <= num; i++) head[i] = 0;
    }
};

struct directedGraph : adjacencyList {
    int* color[2];
    int dfn[400005], low[400005], stack[400005], top, num;
    int component[400005], SCCNum;
    bool val[200005], inStack[400005];

    directedGraph() {
        clear();
        top = 0;
        memset(inStack, 0, sizeof inStack);
    }

    void clear() {
        adjacencyList::clear(4 * num);
        SCCNum = 0;
        for (int i = 0; i <= 4 * num; i++) dfn[i] = 0;
    }

    void tarjan(int cur) {
        low[cur] = dfn[cur] = ++dfn[0], stack[++top] = cur, inStack[cur] = true;
        for (int i = head[cur]; i; i = next[i]) {
            int next = to[i];
            if (!dfn[next]) {
                tarjan(next);
                low[cur] = std::min(low[cur], low[next]);
            }
            else if (inStack[next]) low[cur] = std::min(low[cur], dfn[next]);
        }

        if (low[cur] == dfn[cur]) {
            SCCNum++, component[cur] = SCCNum;
            while (stack[top] != cur) {
                component[stack[top]] = SCCNum;
                inStack[stack[top]] = false, top--;
            }
            inStack[cur] = false, top--;
        }
    }

    void build() {
        for (int i = 1; i <= num; i++) {
            insert(color[0][i], color[1][i] + 2 * num), insert(color[1][i], color[0][i] + 2 * num);
            insert(color[0][i] + 2 * num, color[1][i]); insert(color[1][i] + 2 * num, color[0][i]);
        }
    }

    bool process() {
        for (int i = 1; i <= 4 * num; i++)
            if (!dfn[i]) tarjan(i);
        for (int i = 1; i <= 2 * num; i++) {
            if (component[i] == component[i + 2 * num]) return false;
            val[i] = component[i] > component[i + 2 * num];
        }
        return true;
    }
};

struct unrootedTree : adjacencyList {
    int color[2][100005], num;
    directedGraph relationship;

    unrootedTree() {
        relationship.color[0] = color[0], relationship.color[1] = color[1];
    }

    void reset(int num) {
        this -> num = num, relationship.num = num;
        adjacencyList::clear(2 * num); relationship.clear();
        for (int i = 1; i <= num; i++) color[0][i] = color[1][i] = 0;
    }

    void insert(int x, int y) {
        adjacencyList::insert(x, y);
        adjacencyList::insert(y, x);
    }

    void build(int cur, int fa) {
        for (int i = head[cur]; i; i = next[i]) {
            int next = to[i];
            if (next == fa) continue;
            relationship.insert(cur, next), relationship.insert(next + 2 * num, cur + 2 * num);
            build(next, cur);
        }
    }

    bool process() {
        relationship.insert(color[0][1], color[0][1] + 2 * num);
        build(color[0][1], 0);
        relationship.build();
        if (relationship.process()) return true;
        
        relationship.clear();
        relationship.insert(color[1][1], color[1][1] + 2 * num);
        build(color[1][1], 0);
        relationship.build();
        if (relationship.process()) return true;
        return false;
    }
};

unrootedTree tree;

void solve() {
    int n; std::cin>>n;
    tree.reset(n);
    for (int i = 1; i <= 2 * n; i++) {
        int c; std::cin>>c;
        if (tree.color[0][c]) tree.color[1][c] = i;
        else tree.color[0][c] = i;
    }
    for (int i = 1; i < 2 * n; i++) {
        int x, y; std::cin>>x>>y;
        tree.insert(x, y);
    }
    if (tree.process()) {
        for (int i = 1; i <= 2 * n; i++)
            if (tree.relationship.val[i]) std::cout<<i<<" ";
    }
    else std::cout<<-1;
    std::cout<<"\n";
}

int main() {
    std::ios::sync_with_stdio(0);
    std::cin.tie(0); std::cout.tie(0);
    int t; std::cin>>t;
    while (t-->0) solve();
}
```
