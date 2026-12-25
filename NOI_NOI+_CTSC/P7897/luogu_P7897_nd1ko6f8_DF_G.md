# Problem
给定一棵有 $n$ 个结点以 $1$ 为根的树。每一个节点的点权是 $a_i$ 。给定 $m$ 个询问，每一次给定一个节点 $u$ 与一个参数 $x$ 使得每一个节点增加 $x$ 。求所有完全在 $x$ 子树内并包含 $u$ 的联通点的集合，求权值的最大的可能（每一个询问相互独立）。
# Solution
思考部分分。由于我们对于每一个问题必然是包含 $u$ 的。这里有一个性质：**如果没有选点 $v$ 就不能选以 $v$ 为根的子树**。那么我们就对每一个询问跑一次树上 DP。列出转移式子
$$dp_u= \sum_{v∈son(u)}max(dp_v,0)$$
也就是说我们可以动态模拟连边与断边（有在原来子树中 $dp_v≥0$ 的连边，否则断边），就可以转为问题
$$dp_u=\sum_{v∈son(u)}dp_v$$
显然点的贡献就是子树 $a$ 的和加上子树大小乘上 $x$。根据上面连边与断边的定义如果 $>0$ 可以往上连边。否则断边。显然此时 $x≥⌈\frac{-sum}{siz}⌉$。（由于 $siz≥1$ 可以放心同时除以 $siz$）。\
接下来的问题就是如何动态处理连边与断边。问题是可以离线操作的，显然如果我们把问题按照 $x$ 升序排序就不用再处理断边（因为 $sum+siz×x$ 此时单调递增。当然降序就是先连再在离线处理断边只不过会复杂）。考虑到 $x$ 暂时一定，故考虑维护 $sum$ 与 $siz$。\
我们预处理每一个数往上打通，1号点作为树根不参与打通。当前已经被打通（此时链已经联通，即已经被我们打通）需要记录信息的更改。那么我们需要一个查询和区间修改的东西维护原树。这里可以使用树状数组来维护 $sum$ 和 $siz$。注意加上的时候我们要加到原树父亲上，而不是连通块根上，减就是此时参与计算的点 $u$ 的父亲所在的连通块根来减。最后得到值查询，应该使用 DFS 序进行整个子树的信息查询以判定父亲能不能处理，不能就重新放入队列，否则继续往前打通。（逐个进行检查能否打通即可。）连边我使用了一只并查集。
# Code
```c++
#include<bits/stdc++.h>
#define int long long
using namespace std;

const int N = 1e6 + 5;

//链式前向星存图
int hd[N], vr[N], nx[N], tot;
//树的基本信息
int n, m, a[N], fa[N], dfn[N], sz[N], idx;
int ans[N];

//树状数组 
int t1[N], t2[N]; //t1 是子树的大小，而 t2 是子树的信息和 
inline int lowbit(int x) { 
	return x & (-x); 
}
inline void add1(int x,int k) { 
	for(register int i = x;i <= n;i += lowbit(i)) t1[i] += k;
}
inline int ask1(int x) { 
	int ans = 0; 
	for(register int i = x;i;i -= lowbit(i)) ans += t1[i]; 
	return ans; 
}
inline int query1(int x,int y) { 
	return ask1(y) - ask1(x - 1); 
}
inline void add2(int x,int k) { 
	for(register int i = x;i <= n;i += lowbit(i)) t2[i] += k;
}
inline int ask2(int x) { 
	int ans = 0; 
	for(register int i = x;i;i -= lowbit(i)) ans += t2[i]; 
	return ans; 
}
inline int query2(int x,int y) { 
	return ask2(y) - ask2(x - 1); 
}
//并查集 维护每一个点打通到的祖先
int ds[N];
inline void init() {
	for(register int i = 1; i <= n; i++) ds[i] = i; 
}
inline int find(int x) { 
	return x == ds[x] ? x : ds[x] = find(ds[x]);
}

//优先队列
struct node {
    int v; 
	int x;
};
inline bool operator < (node x, node y) { return x.v > y.v; }
priority_queue<node> q;

//离线查询
struct edge {
    int x,k,id;
} b[N];
inline bool operator < (edge x, edge y) { return x.k < y.k; }

inline int read() {
    int s = 0, f = 1; char ch = getchar();
    while(!isdigit(ch)) { if(ch == '-') f = -1; ch = getchar(); }
    while(isdigit(ch)) s = (s << 3) + (s << 1) + (ch ^ 48), ch = getchar();
    return s * f;
}
inline void write(int x){
    if(x == 0){putchar('0');return;}
    if(x < 0){putchar('-');x = -x;}
    if(x >= 10) write(x / 10); 
    putchar(x % 10 + '0');
}
inline void add(int x, int y) {
    vr[++tot] = y;
    nx[tot] = hd[x];
    hd[x] = tot;
}

inline void dfs(int u) {
    dfn[u] = ++idx;
    sz[u] = 1;
    for(int i = hd[u];i;i = nx[i]) {
        dfs(vr[i]);
        sz[u] += sz[vr[i]];
    }
}

inline int calc(int sum, int sz) {
    if(sum >= 0) return -(sum / sz);
    else return (-sum + sz - 1) / sz;
}

inline void del(int x, int k) {
    while(x != 1) {
        int f = fa[x]; //x 的原树父亲
        int w = find(f); //父亲所在的连通块根
        if(w == 0) break;
        
        int siz = query1(dfn[x],dfn[x] + sz[x] - 1); //当前的子树大小 
        int sum = query2(dfn[x],dfn[x] + sz[x] - 1); //子树的信息和 
        
        //加到原树父亲上，而不是连通块根上！
        add1(dfn[f], siz); 
        add2(dfn[f], sum); 
        
        if(fa[w] != 0) { //树上差分 
            add1(dfn[fa[w]],-siz); 
            add2(dfn[fa[w]],-sum); 
        }
        
        ds[x] = w; //x 合并到 w
        
        siz = query1(dfn[w],dfn[w] + sz[w] - 1); //父亲的子树大小 
        sum = query2(dfn[w],dfn[w] + sz[w] - 1); //父亲的子树信息和 
        
        if(sum + siz * k < 0) { //父亲还不能处理，重新放入队列
            q.push({calc(sum,siz),w});
            break;
        } else x = w; //否则继续往前
    }
}

signed main() {
	freopen("converge.in","r",stdin);
	freopen("converge.out","w",stdout);
    n = read(); m = read();
    init();
    
    for(register int i = 2;i <= n;++i) {
        fa[i] = read();
        add(fa[i], i);
    }
    dfs(1);
    
    for(register int i = 1;i <= n;++i) {
        a[i] = read();
        add1(dfn[i],1);
        add2(dfn[i],a[i]);
        if(i != 1) {
            add1(dfn[fa[i]],-1); 
            add2(dfn[fa[i]],-a[i]); //差分处理信息
			//预处理每一个数往上打通，1号点不打通
			q.push({calc(a[i],1),i});
        }
    }
    //离线处理查询
    for(register int i = 1;i <= m;++i) b[i] = {read(),read(),i};
    sort(b + 1,b + m + 1);
    
    for(register int i = 1;i <= m;++i) {
        int x = b[i].x;
        int k = b[i].k;
        
        while(!q.empty() && q.top().v <= k) { //需要保证当前可以删
            node t = q.top(); 
			q.pop();
            if(find(t.x) != t.x) continue; //当前点已经被打通了
            del(t.x, k);
        }
        
        int siz = query1(dfn[x],dfn[x] + sz[x] - 1); //子树大小
        int sum = query2(dfn[x],dfn[x] + sz[x] - 1); //子树信息和
        ans[b[i].id] = sum + siz * k;
    }
    
    for(register int i = 1;i <= m;++i) write(ans[i]),puts("");
    return 0;
}
```
