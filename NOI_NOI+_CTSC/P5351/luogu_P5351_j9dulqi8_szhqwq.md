## $\tt{Solution}$

套路与 [P7283](https://www.luogu.com.cn/problem/P7283) 相同。

可以使用点分治套树状数组解决问题。

对于一条长度为 $l$ 的链，其价值 $w$ 为所经过的边的权值的**最大值**，题目要求满足条件 $L \le l \le R$ 的链的条数。首先将存下来的链根据 $w$ 从小到大排序，我们去考虑有多少条链能够与之合并，相当于去查找此前的链中满足 $L \le l + l'\le R$ 的个数，可以使用树状数组维护。

这样就是一个二维偏序问题，第一维 $w$ 排序处理，第二维在树状数组中查找满足条件的链的个数。

注意处理同一个子树里计算重复的情况，需要单独在统计一个子树内的链时减去。

题目中 $(x,y)$ 与 $(y,x)$ 为不同情况，所以最后答案乘 $2$ 即可。

```cpp
const int N = 1e6 + 10,inf = 1e9,mod = 998244353;
const ll inff = 1e18;
int n,L,R,rt,sum;
int h[N],e[N],ne[N],w[N],idx;
PII dd[N]; int cnt;
int mx[N],siz[N],dist[N]; 
bool vis[N]; int res;
PII aa[N]; int cc;
struct BIT {
    int tr[N];
    il int lowbit(int x) { return  x & -x; }

    il void add(int x,int k) {
        for (; x <= n; x += lowbit(x)) tr[x] += k;
    }

    il int ask(int x) {
        if (x < 0) x = 0;
        int res = 0;
        for (; x; x -= lowbit(x)) res += tr[x];
        return res;
    }
} bit;

il void add(int a,int b,int c) {
    e[idx] = b;
    w[idx] = c;
    ne[idx] = h[a];
    h[a] = idx ++;
}

il void calcsiz(int u,int fa) {
    siz[u] = 1;
    mx[u] = 0;
    for (int i = h[u]; ~i; i = ne[i]) {
        int j = e[i];
        if (j == fa || vis[j]) continue;
        calcsiz(j,u);
        chmax(mx[u],siz[j]);
        siz[u] += siz[j];
    }
    chmax(mx[u],sum - siz[u]);
    if (mx[u] < mx[rt]) rt = u;
}

il void calcdist(int u,int fa,int nowdis) {
    dd[++ cnt] = {dist[u],nowdis};
    if (nowdis >= R) return ;
    for (int i = h[u]; ~i; i = ne[i]) {
        int j = e[i];
        if (j == fa || vis[j]) continue;
        dist[j] = max(dist[u],w[i]);
        calcdist(j,u,nowdis + 1);
    }
}

il void calcans(int u) {
    cc = 0;
    for (int i = h[u]; ~i; i = ne[i]) {
        int j = e[i];
        if (vis[j]) continue;
        cnt = 0; dist[j] = w[i]; calcdist(j,u,1);
        sort(dd + 1,dd + cnt + 1);
        rep(i,1,cnt) {
            res -= dd[i].fst * (bit.ask(R - dd[i].snd) - bit.ask(L - dd[i].snd - 1));
            bit.add(dd[i].snd,1);
        }
        rep(i,1,cnt) bit.add(dd[i].snd,-1),aa[++ cc] = dd[i];
        // cout << res << endl;
    }
    sort(aa + 1,aa + cc + 1);
    rep(i,1,cc) {
        res += aa[i].fst * (bit.ask(R - aa[i].snd) - bit.ask(L - aa[i].snd - 1));
        bit.add(aa[i].snd,1);
    }
    rep(i,1,cc) {
        if (aa[i].snd >= L) res += aa[i].fst;
        bit.add(aa[i].snd,-1);
    }
}

il void dfz(int u) {
    vis[u] = 1;
    calcans(u);
    for (int i = h[u]; ~i; i = ne[i]) {
        int j = e[i];
        if (vis[j]) continue;
        mx[0] = inff;
        rt = 0; sum = siz[j];
        calcsiz(j,0);
        dfz(rt);
    }
}

il void solve() {
    //------------code------------
    memset(h,-1,sizeof h);
    read(n,L,R);
    rep(i,1,n - 1) {
        int a,b,c; read(a,b,c);
        add(a,b,c); add(b,a,c);
    }
    mx[0] = n; rt = 0; sum = n;
    calcsiz(1,0);
    dfz(rt);
    write(res << 1,'\n');
    return ;
}
```
