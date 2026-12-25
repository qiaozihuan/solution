第一眼：这不是[【模板】可持久化并查集](https://www.luogu.com.cn/problem/P3402)吗？然后发现 $n,m \leq 10^6$，然而在线维护可持久化并查集是 $O(m \log^2 n)$，无法通过本题。

考虑时间戳可以构建成一棵树，形如题目中给的那样。

![时间戳示意](https://cdn.luogu.com.cn/upload/image_hosting/hecbro8g.png)

若一个操作从第 $k$ 个操作转移，则我们称这个操作是第 $k$ 个操作的“儿子节点”，第 $k$ 个操作是这个操作的“父亲节点”。我们无法记录每个点的状态，但我们可以只处理从父亲到儿子的转移与儿子回到父亲的转移，这样一步步转移就是对的。

### 正序（父亲到儿子）

**操作1（合并）**

按照正常并查集做即可，注意本题不能进行路径压缩，所以只按秩合并。

**操作2（灭绝）**

考虑灭绝相当于将此节点的 $fa$ 设为 0，同时将所在连通块 $sz$ 减 1 即可。然而直接这样有可能影响到它在并查集上的儿子，所以我们不妨建立虚点（$i+n$），让所有子结点都连接到虚点上，这样原节点的操作就不会影响到子结点。

**操作3（离开）**

考虑直接离开即可，因为有了虚点，所以不会影响到其他点。

**统计答案**

按照正常并查集查即可

### 倒序（儿子到父亲）

**操作1（合并）**

考虑反过来就是将该点与该点的子结点全部独立，因为子结点连在虚点（$i+n$）上，所以将 $i + n$ 的 $fa$ 设为自己同时处理一下原连通块的 $sz$ 即可。

**操作2（灭绝）**

考虑倒过来就是复活某一节点，在灭绝时记录原 $fa$，复活时连上并处理即可。

**操作3（离开）**

显然相当于反向离开，记录一下离开前的父节点即可。

**统计答案**

无需额外处理。

### 复杂度

时间复杂度 $O((n+m)\log n)$，空间复杂度 $O(n+m)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 1e6 + 5;
int n, m;
int fa[2 * N], sz[2 * N];//并查集
struct Query{//离线处理询问
    int op, k, a, b;
    int ans, lstfa;
}qu[N];
vector<int> son[N];//时间戳建树
int find(int x){
    if(x == 0) return 0;
    if(fa[x] == x) return x;
    return find(fa[x]);
}
void dfs(int u){//在时间戳树上遍历
    if(u == 0){
        //什么都不做
    }else if(qu[u].op == 4){//统计答案
        if(find(qu[u].a) == find(qu[u].b) && find(qu[u].a) != 0) qu[u].ans = 1;
        else qu[u].ans = 0;
    }else if(qu[u].op == 5){//统计答案
        qu[u].ans = sz[find(qu[u].a)];
    }else if(qu[u].op == 1){//merge即可
        qu[u].a = find(qu[u].a); qu[u].b = find(qu[u].b);
        if(qu[u].a != 0 && qu[u].b != 0 && qu[u].a != qu[u].b){
            if(sz[qu[u].a] > sz[qu[u].b]) swap(qu[u].a, qu[u].b);
            fa[qu[u].a] = qu[u].b;
            sz[qu[u].b] += sz[qu[u].a];
        }
    }else if(qu[u].op == 2){//灭绝
        qu[u].lstfa = fa[qu[u].a];
        if(fa[qu[u].a] != 0){
            sz[find(qu[u].a)] -= 1;
            fa[qu[u].a] = 0;
        }
    }else if(qu[u].op == 3){//离开&加入
        if(find(qu[u].a) != 0 && find(qu[u].b) != 0){
            qu[u].lstfa = fa[qu[u].a];
            qu[u].b = find(qu[u].b);
            sz[find(qu[u].a)] -= 1;
            fa[qu[u].a] = qu[u].b;
            sz[qu[u].b] += 1;
        }
    }
    for(int v : son[u]){
        dfs(v);//去子结点
    }
    //回撤
    if(u == 0){
        //do nothing
    }else if(qu[u].op == 1){//带着子树离开即可，使用虚点
        if(qu[u].a != qu[u].b && qu[u].a != 0 && qu[u].b != 0){
            sz[find(qu[u].a)] -= sz[qu[u].a];
            fa[qu[u].a] = qu[u].a;
        }
    }else if(qu[u].op == 2){//复活
        if(qu[u].lstfa != 0){
            fa[qu[u].a] = qu[u].lstfa;
            sz[find(qu[u].a)] += 1;
        }
    }else if(qu[u].op == 3){//相当于反过来的 离开&加入
        if(find(qu[u].a) != 0 && find(qu[u].b) != 0){
            fa[qu[u].a] = qu[u].lstfa;
            sz[find(qu[u].a)] += 1;
            sz[qu[u].b] -= 1;
        }
    }
}
int main(){
    ios::sync_with_stdio(0); cin.tie(0); cout.tie(0);
    cin >> n >> m;
    for(int i = 1; i <= n; ++i){
        fa[i] = i + n; fa[i + n] = i + n;//虚点
        sz[i] = 1; sz[i + n] = 1;//sz是指连通块实点个数
    }
    for(int i = 1; i <= m; ++i){
        cin >> qu[i].op >> qu[i].k >> qu[i].a;
        if(qu[i].op == 1 || qu[i].op == 3 || qu[i].op == 4){
            cin >> qu[i].b;
        }
        son[qu[i].k].push_back(i);//建树
    }
    dfs(0);//时间戳遍历
    for(int i = 1; i <= m; ++i){
        if(qu[i].op == 4){
            if(qu[i].ans) cout << "Yes" << "\n";
            else cout << "No" << "\n";
        }else if(qu[i].op == 5){
            cout << qu[i].ans << "\n";
        }
    }
    return 0;
}
```

特别注意：千万要记得特判已灭绝的家族。
