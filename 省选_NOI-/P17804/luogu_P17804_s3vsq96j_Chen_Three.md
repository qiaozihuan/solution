## 题意

维护 $n$ 个集合，初始每个集合 $s_i = \{ i \}$，需要支持以下几个操作：

- 合并 $a,b$ 两个集合。
- 将 $a$ 删除。
- 将 $a$ 放入 $b$ 所在集合。
- 判断 $a,b$ 是否属于同一集合
- 查询 $a$ 所在集合大小。

特别地，每个操作都基于给定的前驱 $k$ 操作后进行修改、查询。

## 题解

看到这道题比较容易想到并查集（或者至少是支持合并的数据结构），然而 $k$ 的限制导致我们不能直接随意合并。这时可能有人会想到可持久化并查集，这个数据结构或许也可以做，但整体实现难度较高，且有许多细节。

我们发现，一个操作只会有一个前驱，这是树的结构。我们不妨将操作顺序建成一个树的结构去考虑问题（有意思的是，你可以把它的分叉想象为“平行时空”，使用树型结构无疑是精准的）。

此时对于树上的一条从根到叶子的路径就是按照时间顺序发生的了，然而当我们走到叶子，回溯到父亲节点去更新其他叶子的答案时不能受到当前位置的影响，因此我们考虑回溯的时候撤销。

对于查询操作直接计算答案即可，但对于修改操作，我们需要在进入这次递归的时候加入自己的修改，在回溯的时候撤销修改，于是我们使用可撤销并查集来维护（可撤销不是可持久化）。

考虑一操作的逆操作就是让 $a,b$ 在合并处分裂，二操作的逆操作等价于让 $a$ 复活；三操作的逆操作等价于让 $a$ 回到原来的位置；我们发现这几个操作都是不难操作的，分裂由于需要记录合并边，因此用一个stack存。

在实现上，有若干细节，比如我的写法对于三操作其实写的是让 $a$ 先死掉，但不真正删除，然后克隆一个新节点并与 $b$ 合并，此时它的逆操作应该是：分裂新节点，删除当前节点，复活 $a$。

还有就是由于我们可能之后还会对已经做了三操作的元素进行操作，所以我们需要记录当前元素真正的位置，这个东西可以用vector/stack来存，但是在查询元素各个位置时一定要用这个真实的位置来计算。

## 复杂度分析

### 时间复杂度

由于可撤销并查集不支持路径压缩，因此我们可以按秩合并，这样单次操作都是 $O(\log n)$。每个操作只会操作一次、撤销一次，因此时间复杂度 $O(m \log n)$。

### 空间复杂度

由于这种写法可能会新建节点，所以空间大于节点数，但考虑到一次操作只会更新零次或一次，因此空间复杂度 $O(n + m)$

## 代码

一些细节见代码。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
const int N = 2e6 + 5;//n+m
vector<int> edge[N];
struct Oper{
    int op, a, b;
}oper[N];
int ans[N], n, m;
struct Union{
    #define pii pair<int, int>
    vector<int> pos[N];//每个点的真实位置
    pii st[N];//合并边
    int top, t;
    struct node{
        int siz, fa;
        bool death;
    }uni[N];
    inline int now(int x){//x当前位置
        return pos[x].back();
    }
    inline int new_node(int x){//新建一个节点
        ++t, pos[x].push_back(t), uni[t] = {1, t}, pos[t].push_back(t);
        return t; 
    }
    inline void delete_node(int x){//与new_node对应
        pos[x].pop_back();
    }
    inline void clear(int len){
        t = len;
        for(int i = 0; i <= len; i++) uni[i].siz = 1, uni[i].fa = i, pos[i].push_back(i);
    }
    inline int find(int x){
        if(x == uni[x].fa) return x;
        return find(uni[x].fa);
    }
    inline void merge(int x, int y){//按秩合并
        x = find(now(x)), y = find(now(y));
        if(uni[x].siz > uni[y].siz) swap(x, y);
        st[++top] = {x, y}, uni[y].siz += uni[x].siz, uni[x].fa = y;
    }
    inline void split(){//与merge对应
        pii now = st[top--];
        uni[now.second].siz -= uni[now.first].siz, uni[now.first].fa = now.first;
    }
    inline void death(int x){//删除当前节点
        uni[find(now(x))].siz--, uni[now(x)].death = 1;
    }
    inline void alive(int x){//与death对应
        uni[find(now(x))].siz++, uni[now(x)].death = 0;
    }
}uni;
inline void dfs(int u){
    bool flag, diff = 0;
    if(!u) flag = 0;
    else flag = !(uni.uni[uni.now(oper[u].a)].death || uni.uni[uni.now(oper[u].b)].death);//这一段细节比较多，不能在同一集合、不能这个点已被删除
    if(oper[u].op == 1) if(flag && uni.find(uni.now(oper[u].a)) != uni.find(uni.now(oper[u].b))) uni.merge(oper[u].a, oper[u].b), diff = 1;//注意我在uni的函数中都写了now()，但find不能在内部写，所有这里一定要记得加now()，赛时因为这个吃了罚时
    if(oper[u].op == 2) if(flag) uni.death(oper[u].a);
    if(oper[u].op == 3) if(flag && uni.find(uni.now(oper[u].a)) != uni.find(uni.now(oper[u].b))) uni.death(oper[u].a), uni.merge(uni.new_node(oper[u].a), oper[u].b), diff = 1;
    if(oper[u].op == 4) if(flag) ans[u] = (uni.find(uni.now(oper[u].a)) == uni.find(uni.now(oper[u].b)));
    if(oper[u].op == 5) if(flag) ans[u] = uni.uni[uni.find(uni.now(oper[u].a))].siz;
    for(int v : edge[u]) dfs(v);
    if(oper[u].op == 1) if(flag && diff) uni.split();
    if(oper[u].op == 2) if(flag) uni.alive(oper[u].a);
    if(oper[u].op == 3) if(flag && diff) uni.split(), uni.delete_node(oper[u].a), uni.alive(oper[u].a);//撤销，注意3的顺序
}
int main(){
	ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
    int op, k, a, b;
    cin >> n >> m;
    for(int i = 1; i <= m; i++){
        cin >> op >> k >> a, b = 0;
        if(op == 1 || op == 3 || op == 4) cin >> b;
        edge[k].push_back(i), oper[i] = {op, a, b}; 
    }
    uni.clear(n);
    dfs(0);
    for(int i = 1; i <= m; i++){
        if(oper[i].op == 4) cout << (ans[i] ? "Yes\n" : "No\n");
        if(oper[i].op == 5) cout << ans[i] << "\n"; 
    }
    return 0;
}
```
