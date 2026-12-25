很暴力的思路：将所有有祖孙关系的节点两两连边，边权为所有数的异或和，然后跑一边最小生成树，在生成树上求两点之间的边权最大值。

这个做法的时间复杂度是 $O(n^2)$ 的，所以我们需要想办法优化它。很明显就是要在一开始去掉那些没有用的边。这时就用到了异或的一个性质：当 $w_1$ 和 $w_2$ 最高位相同时，$w_1\oplus w_2\le\min\{w_1,w_2\}$。所以当一个点到其祖先节点有两条边权最高位相同的边，可以只取最小的边，因为另一条边一定在那两个点之间取到过，还一定不劣。

所以，现在需要求对于每个节点 $i$ 的每个位 $j$，到其祖先节点的边最高位为 $j$ 的边权的最小值。维护每个点到根节点的异或和，会发现问题转化为找前面异或和最高位为 $j$ 的最小异或和，可以直接上 01Trie 解决。

代码：
```cpp
#include <bits/stdc++.h>
using namespace std;
int tot, s[50005], fa[50005], id[1 << 20], depth[50005], f[50005][20], maxn[50005][20];
vector<pair<int, int> > g[50005], r[50005];
class Trie{
    private:
    int tot = 0, cnt[2000005], ch[2000005][2];
    public:
    set<int> ed[2000005];
    void insert(int x, int y){
        int p = 0;
        for(int i = 19; i >= 0; i--){
            int num = (x >> i & 1);
            if(!ch[p][num]) ch[p][num] = ++tot;
            p = ch[p][num];
            cnt[p]++;
        }
        id[x] = p;
        ed[p].insert(y);
    }
    void del(int x, int y){
        int p = 0;
        for(int i = 19; i >= 0; i--){
            int num = (x >> i & 1);
            p = ch[p][num];
            cnt[p]--;
        }
        ed[p].erase(y);
    }
    int query(int x, int y){
        int ans = 0, p = 0;
        for(int i = 19; i >= 0; i--){
            int num = (x >> i & 1);
            if(i > y){
                if(!ch[p][num] || cnt[ch[p][num]] == 0) return -1;
                p = ch[p][num];
            }
            else if(i == y){
                if(!ch[p][!num] || cnt[ch[p][!num]] == 0) return -1;
                ans += (1 << i);
                p = ch[p][!num];
            }
            else{
                if(ch[p][num] && cnt[ch[p][num]]) p = ch[p][num];
                else if(ch[p][!num] && cnt[ch[p][!num]]){
                    ans += (1 << i);
                    p = ch[p][!num];
                }
                else return -1;
            }
        }
        return ans;
    }
};
Trie tr;
struct edge{
    int u, v, w;
    bool operator < (edge a) const {
        return w < a.w;
    }
}e[2000005];
int find(int x){
    if(fa[x] == x) return x;
    return fa[x] = find(fa[x]);
}
void merge(int x, int y){
    int fx = find(x), fy = find(y);
    fa[fx] = fy;
}
void dfs1(int x, int fa){
    for(auto i : g[x]){
        if(i.first == fa) continue;
        s[i.first] = s[x] ^ i.second;
        dfs1(i.first, x);
    }
}
void dfs2(int x, int fa){
    for(int i = 19; i >= -1; i--){
        int w = tr.query(s[x], i);
        if(w == -1) continue;
        int to = *tr.ed[id[w ^ s[x]]].begin();
        e[++tot] = {x, to, w};
    }
    tr.insert(s[x], x);
    for(auto i : g[x]){
        if(i.first == fa) continue;
        dfs2(i.first, x);
    }
    tr.del(s[x], x);
}
void dfs3(int x, int fa, int w){
    depth[x] = depth[fa] + 1;
    f[x][0] = fa;
    maxn[x][0] = w;
    for(int i = 1; i <= 17; i++){
        f[x][i] = f[f[x][i - 1]][i - 1];
        maxn[x][i] = max(maxn[x][i - 1], maxn[f[x][i - 1]][i - 1]);
    }
    for(auto i : r[x]){
        if(i.first == fa) continue;
        dfs3(i.first, x, i.second);
    }
}
int lca(int x, int y){
    if(depth[x] < depth[y]) swap(x, y);
    for(int i = 17; i >= 0; i--){
        if(depth[f[x][i]] >= depth[y]) x = f[x][i];
    }
    if(x == y) return x;
    for(int i = 17; i >= 0; i--){
        if(f[x][i] != f[y][i]){
            x = f[x][i];
            y = f[y][i];
        }
    }
    return f[x][0];
}
int query_max(int x, int y){
    int z = lca(x, y), ans = 0;
    for(int i = 17; i >= 0; i--){
        if(depth[f[x][i]] >= depth[z]){
            ans = max(ans, maxn[x][i]);
            x = f[x][i];
        }
    }
    for(int i = 17; i >= 0; i--){
        if(depth[f[y][i]] >= depth[z]){
            ans = max(ans, maxn[y][i]);
            y = f[y][i];
        }
    }
    return ans;
}
void init(int n, vector<int> p, vector<int> w){
    for(int i = 1; i < n; i++) g[p[i]].push_back({i, w[i]});
    dfs1(0, 0);
    dfs2(0, 0);
    sort(e + 1, e + tot + 1);
    for(int i = 0; i < n; i++) fa[i] = i;
    for(int i = 1; i <= tot; i++){
        if(find(e[i].u) == find(e[i].v)) continue;
        merge(e[i].u, e[i].v);
        r[e[i].u].push_back({e[i].v, e[i].w});
        r[e[i].v].push_back({e[i].u, e[i].w});
    }
    dfs3(0, 0, 0);
}
int minimum_energy(int u, int v){
    return query_max(u, v);
}
```
