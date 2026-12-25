~~你说得对，但是“点现钱”是一种电击疗法。在“入院盟友必读”上写着：“在这个大家庭里，要杜绝一切社会上的不良习气。我们最痛恨的就是‘口是心非、表里不一、言而无信、承而不诺、耍小聪明、出尔反尔、执迷不悟’，违反任意一条就等于‘触电’，要做物理治疗，也称‘醒脑治疗’，俗称‘点现钱’。”~~

一道很好的 Dijkstra。还是不太懂于是写个题解试图弄醒自己。

### 30 pts
暴力建图 Dijkstra 都会吧。

### 50 pts
据说这题 vector 存图比前向星快？没试过。

### 100 pts?
据说斐波那契堆能把单次询问时间压到 $\mathrm{O}(n \log n + m)$？不会。

### 100 pts
题目给的图很特殊，每个点的出边的边权相等，所以每个点的距离加上边权也是一定的。把这个扔进堆里贪心就能做到第一次松弛就是最优的。单次询问复杂度是 $\mathrm{O}(n \log n + m)$。

```
#include <bits/stdc++.h>
#define llong long long
#define N 4503
#define M 25000007
using namespace std;

#define bs (1<<20)
char buf[bs], *p1, *p2;
#define gc() (p1==p2&&(p2=(p1=buf)+fread(buf,1,bs,stdin),p1==p2)?EOF:*p1++)
inline int read(){
    int x = 0, w = 1;
    char ch = gc();
    while(ch < '0' || ch > '9'){
        if(ch == '-') w = -w;
        ch = gc();
    }
    while(ch >= '0' && ch <= '9')
        x = (x<<3)+(x<<1)+(ch^48), ch = gc();
    return x*w;
}

int T, n;
int a[N];
int to[M], nxt[M], head[M], gsiz;
#define mkarc(u,v) (++gsiz, to[gsiz]=v, nxt[gsiz]=head[u], head[u]=gsiz)

inline int gcd(int a, int b){
    return b ? gcd(b, a%b) : a;
}

void _prework(){
	T = read(), n = read();
    for(int i = 2; i <= n; ++i)
        for(int j = i+1; j <= n; ++j)
            if(gcd(i, j) == 1) mkarc(i, j), mkarc(j, i);
    return;
}

typedef pair<int, int> Node;
priority_queue<Node, vector<Node>, greater<Node> > pq;
int dis[N];

void _init(){
    while(pq.size()) pq.pop();
    for(int i = 1; i <= n; ++i) dis[i] = 1e9+7;
    return;
}

int _main(){
    int s = read(), t = read();
    for(int i = 1; i <= n; ++i) a[i] = read();
    dis[s] = a[s];
    pq.emplace(a[s], s);
    while(pq.size()){
        Node now = pq.top(); pq.pop();
        int u = now.second, w = now.first;
        for(int i = head[u]; i; i = nxt[i]){
            int v = to[i];
            if(w < dis[v]){
                dis[v] = w;
                if(v == t) goto ret;
                pq.emplace(w+a[v], v);
            }
        }
    }
    ret:;
    if(dis[t] > 1e9) puts("-1");
    else printf("%d\n", dis[t]);
    return 0;
}

int main(){
//	freopen("in.txt", "r", stdin);
    _prework();
    while(T--) _init(), _main();
    return 0;
}
```
