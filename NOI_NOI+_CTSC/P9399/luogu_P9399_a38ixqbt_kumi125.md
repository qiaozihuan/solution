# 前言
初一的区都能切的题。

# [P9399 「DBOI」Round 1 人生如树](https://www.luogu.com.cn/problem/P9399)
## 题意
给定一棵有点权的树，且有两种操作：

- 添加一个新点，将他连接向 $u$，点权为 $w$。

- 将 $(u_1,v_1)$ 和 $(u_2,v_2)$ 的路径上的点的点权依次写下，设第一条路径上的点是 $A_1,A_2,\cdots,A_x$，第二条上的路径是 $B_1,B_2,\cdots,B_y$，求出前缀有多少个位置满足 $A_i + i = b_i\;(1 \le i \le \min\{x,y\})$。

## 思路
我们首先发现，如果现在添加了一个点，其实对于原来的所有路径上的点都不会改变，所以我们可以通过把操作离线下来，接着有限把所有加点操作执行，然后再去完成后续的询问。

接着可以发现，如果把 $A_i + i$ 也表示为一个序列，则问题转换为，给定两个序列，求出他们的最长公共前缀，显然可以使用二分加哈希，如果当前前缀哈希相等，就继续往后找，反之往前找。但我们此时的路径不是固定的，不好处理所有的 $A_i + i$，所以我们先来观察一下哈希的式子：

$$(A_1 + 1) \times base^{x-1} + (A_2 + 2) \times base^{x-2} + \cdots + (A_{x-1} + x - 1) \times base^1 + (A_x + x) \times base^0$$

不妨把括号内的常数项提出，即：

$$(A_1 \times base^{x-1} + A_2 \times base^{x-2} + \cdots + A_{x-1} \times base
^1 + A_x \times base^0) + \big[1 \times base^{x-1} + 2 \times base^{x-2} + \cdots + (x-1) \times base^1 + x \times base^0\big]$$

此时常数项组成的哈希值可以通过递推预处理出来，设 $init_i = \displaystyle \sum_{j=1}^i j \times base^{i-j}$，很显然可以通过 $init_i = init_{i - 1} \times base + i$ 处理，接下来只需要思考怎么处理路经的点序列的一个前缀的哈希值。

为了方便表示，我们设当前路径为 $(u,v)$，且 $\operatorname{LCA}(u,v) = d$，现在需要求前 $mid$ 个的哈希值。

如果现在 $u$ 到 $d$ 的距离已经大于等于 $mid$，就很好求，可以使用倍增，通过预处理 $l_{u,i}$ 表示 $u$ 节点到 $u$ 节点的 $2^i$ 的父亲之间的哈希值，但如果超过了一般就不是很好求了。

此时右半部分的哈希是从上往下组成的，不好直接倍增从下往上处理，那不妨就从上往下，用 $r_{u,i}$ 表示从 $u$ 的 $2^i$ 父亲到 $u$ 之间的哈希值，这个就可以处理了，只需要在合并时修改为先是父亲的哈希值，再是儿子的哈希值，而且我们取找 $2^i$ 父亲也可以通过倍增处理，然后我们就完成了一道紫题了。

## code
```cpp
#include<bits/stdc++.h>
#define ll long long
#define ull unsigned long long
using namespace std;
const ll N = 2e5 + 5;
const ll M = 1e5 + 5;
const ll INF = 1e18;
const ll MOD = 1e9 + 7;
const ull base = 13331;
struct Query{
    int u1,v1,u2,v2;
};
int n,m,test_id,dep[N],f[N][22];
ull w[N],l[N][22],r[N][22],p[N],init[N];
vector<int> E[N];
vector<Query> g;
void dfs(int u,int fa){
    dep[u] = dep[fa] + 1; //深度为了计算两点之间距离
    f[u][0] = fa;
    l[u][0] = w[u];
    r[u][0] = w[u];
    for(int i = 1;i <= 20;i++){
        f[u][i] = f[f[u][i - 1]][i - 1]; //倍增付清
        l[u][i] = l[u][i - 1] * p[(1 << (i - 1))] + l[f[u][i - 1]][i - 1]; //从下到上哈希
        r[u][i] = r[f[u][i - 1]][i - 1] * p[(1 << (i - 1))] + r[u][i - 1];  //从上到下哈希
    }
    for(auto v : E[u]){
        if(v == fa) continue;
        dfs(v,u);
    }
}
int LCA(int x,int y){ //LCA模板
    if(dep[x] > dep[y]) swap(x,y);
    for(int i = 20;i >= 0;i--){
        if(dep[f[y][i]] >= dep[x]){
            y = f[y][i];
        }
    }
    if(x == y){
        return x;
    }
    for(int i = 20;i >= 0;i--){
        if(f[x][i] != f[y][i]){
            x = f[x][i];
            y = f[y][i];
        }
    }
    return f[x][0];
}
int get(int x,int k){ //预处理x往上2^k父亲
    for(int i = 20;i >= 0;i--){
        if(k >= (1 << i)){
            x = f[x][i];
            k -= (1 << i);
        }
    }
    return x;
}
ull query(int u,int v,int lca,int mid){
    int du = dep[u] - dep[lca],dv = dep[v] - dep[lca] + 1; //这里需要加1的原因是右边才包括LCA这个点
    ull ans = 0;
    int x = u,up = min(du,mid);
    for(int i = 20;i >= 0;i--){
        if(up >= (1 << i)){
            ans = ans * p[(1 << i)] + l[x][i]; //计算哈希值
            x = f[x][i];
            up -= (1 << i);
        }
    }
    int down = mid - du;
    for(int i = 20;i >= 0;i--){
        if(down >= (1 << i)){
            x = get(v,dv - (1 << i)); //跳到父亲
            ans = ans * p[(1 << i)] + r[x][i]; //从上到下的哈希
            down -= (1 << i);
            dv -= (1 << i);
        }
    }
    return ans;
}
bool check(int u1,int v1,int lca1,int u2,int v2,int lca2,int mid){
    return (query(u1,v1,lca1,mid) + init[mid] == query(u2,v2,lca2,mid)); //路径的哈希加上常数项的哈希值等于第二天路径的才可以
}
void work(){
    p[0] = 1;
    for(int i = 1;i < N;i++){
        p[i] = p[i - 1] * base;
        init[i] = init[i - 1] * base + i; //预处理哈希常数项
    }
    cin >> n >> m >> test_id;
    for(int i = 1;i <= n;i++){
        cin >> w[i];
    }
    for(int i = 1;i < n;i++){
        int u,v;
        cin >> u >> v;
        E[u].push_back(v);
        E[v].push_back(u);
    }
    for(int i = 1;i <= m;i++){
        int op;
        cin >> op;
        if(op == 1){
            int u1,v1,u2,v2;
            cin >> u1 >> v1 >> u2 >> v2;
            g.push_back({u1,v1,u2,v2}); //离线群问
        }else{
            int x,d;
            cin >> x >> d;
            n++; //直接添加一个点
            E[n].push_back(x);
            E[x].push_back(n);
            w[n] = d; //点权
        }
    }
    dfs(1,0);
    for(auto e : g){
        int u1 = e.u1,v1 = e.v1,u2 = e.u2,v2 = e.v2;
        int lca1 = LCA(u1,v1),lca2 = LCA(u2,v2);
        int L = -1,R = min(dep[u1] + dep[v1] - 2 * dep[lca1] + 1,dep[u2] + dep[v2] - 2 * dep[lca2] + 1) + 1,mid; //注意只能取到两条路径长度的最小值
        while(L + 1 < R){
            mid = (L + R) >> 1;
            if(check(u1,v1,lca1,u2,v2,lca2,mid)){
                L = mid;
            }else{
                R = mid;
            }
        }
        cout << L << "\n";
    }
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(nullptr);cout.tie(nullptr);
	//freopen(".in","r",stdin);
	//freopen(".out","w",stdout);
	int oT_To = 1;
	//cin >> oT_To;
	while(oT_To--){ work();}
	return 0;
}
```
