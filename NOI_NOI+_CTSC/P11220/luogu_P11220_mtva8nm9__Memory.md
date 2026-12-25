因为看了梦熊的官解之后看傻了，过于简单，然后看了第一篇题解。然后想写一篇说的清楚一些的题解，总而言之就是我太蒟。

以下内容默认已经学过圆方树。

首先，注意到题目中的几个序列关联方式，一个是以两个数为相邻的 3 的倍数连接，另一个是三进制循环连接。这样的序列定义为完美序列。很像建图规则啊，所以就按照这个方式去建图。

然后题目要求我们求解什么？要求对于一个 $z$ 找到所有满足 $x \ne y $ 且以 $x$ 开头 $y$ 结尾的完美序列，与另一个完美序列有且仅有一个交点 $z$。这个时候就会发现，这个条件完美的符合了圆方树的性质。所以第一步先跑 Tarjan 建立圆方树。

因为 $x,y,z$ 的范围在 1 到 $n$，所以都是圆点，只要考虑在圆点上的决策即可。先跑一遍 dfs 求出对于一个节点 $u$ 为子树的根，该子树的圆点数量、子树大小、dfs 序编号。

看到第二个 dfs 对于答案的求解。
- 第 1 层：对于 $z$ 所连接的所有方向，包括父亲。我们要求出从任意两个子树中各取出一个组成一个必定经过 $z$ 的路径，也就是 $\sum_{i < j} a_ia_j$ 可以变形为 $\frac{(\sum a_i) ^ 2 - \sum a_i ^ 2}{2}$
- 第 2 层：发现对于 $z$ 的父亲方向计算的时候，会把 $z$ 当作一个分支，只从中取出一个，并不考虑其中子树两两的组合，这些情况会被漏掉，所以利用树上差分对于 $z$ 子树外增加这些贡献，这些贡献也就是第 1 层的那个公式不带 $z$ 方向，详情可见代码注释。
- 第 3 层：由于本质无根树，所以这个 $z$ 并不一定是那些子节点的父亲，树是可以旋转方向调换父亲儿子关系的，也就是说，对于每一个子树都会存在第 2 层的情况，所以要对每一个儿子都做一次第 2 层的操作。

那这个题就基本结束了，把差分数组累加，第 1 层算出来的总贡献加上第 2 层和第 3 层的补偿贡献就是这个点作为 $z$ 的总贡献，注意下标从 0 开始。

~所以感觉本质还是有点偏向换根啊。~

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
const int N = 3e5 + 5;
int n, w;
int pw[N], lg[N], cnt, num;
int dfn[N], low[N], in[N * 2], siz[N * 2];
ll zsum[N * 2], diff[N * 2], ans[N];
vector<int> g1[N], g2[2 * N];
int id[N * 2], tot;

void init(){
    pw[0] = 1;
    for(int i = 1; i <= 12; i++) pw[i] = pw[i - 1] * 3;
    for(int i = 3; i <= n; i++) lg[i] = lg[i / 3] + 1;
}

stack<int> s;
void tarjan(int u){
    low[u] = dfn[u] = ++num;
    s.push(u);
    for(auto v : g1[u]){
        if(!dfn[v]){
            tarjan(v);
            low[u] = min(low[u], low[v]);
            if(low[v] >= dfn[u]){
                ++cnt;
                int V = 0;
                do{
                    V = s.top();
                    s.pop();
                    g2[cnt].push_back(V);
                    g2[V].push_back(cnt);
                }while(v != V);
                g2[cnt].push_back(u);
                g2[u].push_back(cnt);
            }
        }
        else{
            low[u] = min(low[u], dfn[v]);
        }
    }
}//求圆方树

void dfs1(int u, int fa){
    zsum[u] = (u <= n);
    siz[u] = 1;
    in[u] = ++tot;
    id[tot] = u;
    for(auto v : g2[u]){
        if(v == fa) continue;
        dfs1(v, u);
        siz[u] += siz[v];
        zsum[u] += zsum[v];
    }
}//第一遍dfs求出子树大小，dfs序，子树内圆点个数

void dfs2(int u, int fa){
    ll sum1 = 0, sum2 = 0;
    for(auto v : g2[u]){
        if(v == fa) continue;
        dfs2(v, u);
    }
    if(u > n) return;//只计算圆点

    for(auto v : g2[u]){
        if(v == fa) continue;
        sum1 += zsum[v];
        sum2 += zsum[v] * zsum[v];
    }

    ll deta = sum1 + (sum1 * sum1 - sum2) / 2;
    diff[1] += deta;
    diff[in[u]] -= deta;
    diff[in[u] + siz[u]] += deta;//第二层的补偿，只加u子树外的

    sum2 += 1ll * (n - sum1) * (n - sum1) + 1ll;
    ans[u] = (1ll * (n + 1) * (n + 1) - sum2) / 2;//第一层的基础贡献，因为这里 sum2 要加一些东西，所以先算了第二层的补偿

    for(auto v : g2[u]){
        if(v == fa) continue;
        deta = (1ll * (n - zsum[v] + 1) * (n - zsum[v] + 1) - (sum2 - zsum[v] * zsum[v]));
        deta /= 2;
        diff[in[v]] += deta;
        diff[in[v] + siz[v]] -= deta;//第三层，相当于把树旋转改变父亲关系然后约等于第二层，对v子树内做补偿
    }
}

int main(){
    cin >> n >> w;
    init();

    for(int i = 1; i <= n; i++){
        int u = i, v = i / 3;
        g1[u].push_back(v);
        g1[v].push_back(u);

        if((i % 3 == 0) || i > w) continue;
        int x = (i / 3) + (i % 3) * pw[lg[i]];//这里是因为，相当于整个三进制去掉最后一位，算出最高位的位置，把原先最后一位移动到最高位
        if(i == x || x > n) continue;
        g1[i].push_back(x);
        g1[x].push_back(i);
    }//按照题目所给关系连边
    
    cnt = n;
    for(int i = 0; i <= n; i++){
        if(!dfn[i]) tarjan(i);
    }

    dfs1(0, -1);
    dfs2(0, -1);

    for(int i = 1; i <= tot; i++) diff[i] += diff[i - 1];//累加差分数组
    
    for(int i = 1; i <= tot; i++){
        int x = id[i];
        if(x <= n) ans[x] += diff[i];
    }//如果这个点是圆点那就累加贡献，因为z这个点必须是圆点
    for(int i = 0; i <= n; i++) cout << ans[i] * 2ll << '\n';//乘2是因为算的是无序对，题目要求有序
    return 0;
}
```
