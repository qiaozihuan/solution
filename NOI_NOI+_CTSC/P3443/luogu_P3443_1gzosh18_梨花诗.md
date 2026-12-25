细节有点多。

首先就是要求一个欧拉回路，但是给定了一些类似经过 $x_1$ 这个边后必须走 $x_2$ 这样的限制，欧拉回路的序列里面必须符合这些限制，我们先想想什么是不合法的限制，首先不能有环，其次当你限制了走 $x$ 边后再走 $y$，但是又有新的限制说走了 $x$ 后要走 $z$ 那肯定也是不行的，就是每个边被限制的边有唯一的前驱和后继，没有就是没限制。

所以现在的限制是一堆不相交的链，你可以直接将他缩成一个边跑欧拉回路即可。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define rep(i, a, b) for(int i = (a); i <= (b); i ++ )
#define repf(i, a, b) for(int i = (a); i >= (b); i -- )
typedef long long ll;
const int N = 5e4 + 10;
const int M = 2e5 + 10;
int n, m, E = 1; int head[N], nxt[M], to[M], t, A[M], pre[M], nx[M], fa[M], siz[M];
unordered_map<int, int> mp[N]; pair<int, int> edge[M];
void add(int x, int y) { nxt[E] = head[x]; to[E] = y; head[x] = E ++; }
int find(int x) { return x == fa[x] ? x : fa[x] = find(fa[x]); }
int h[N], nt[M], To[M], EE; int idx[M];
void ADD(int x, int y, int i) { nt[EE] = h[x]; To[EE] = y; idx[EE] = i; h[x] = EE ++; }
int din[N], dout[N]; bool vs[M];int ans[M], top;
void dfs(int u)
{
    for(int &i = h[u]; ~i; i = nt[i])
    {
        if(vs[i]) continue; vs[i] = 1;
        int v = To[i]; int id = idx[i];
        dfs(v); ans[++ top] = id;
    }
}
int main()
{
    ios::sync_with_stdio(0); cin.tie(0); cout.tie(0);
    cin >> n >> m;
    rep(i, 1, m) { int x, y; cin >> x >> y; add(x, y); mp[x][y] = i; fa[i] = i; dout[x]++, din[y]++; siz[i] = 1; edge[i] = {x, y}; }
    rep(i, 1, n) if(din[i] != dout[i]) {cout << "NIE"; return 0;}  
    cin >> t;
    rep(i, 1, t)
    {
        int k; cin >> k; rep(j, 1, k) cin >> A[j];
        vector<int> e;
        rep(j, 1, k - 1) 
        {
            if(! mp[A[j]][A[j+1]]) {cout << "NIE"; return 0;}
            e.push_back(mp[A[j]][A[j+1]]);
        }
        rep(j, 0, (int)e.size() - 2)
        {
            int e1 = e[j], e2 = e[j+1];
            if (nx[e1] == e2 && pre[e2] == e1) continue;
            if (nx[e1] && nx[e1] != e2) { cout << "NIE\n"; return 0; }
            if (pre[e2] && pre[e2] != e1) { cout << "NIE\n"; return 0; }
            int x = find(e1), y = find(e2);
            if(x == y){
                if(siz[x] != m) { cout << "NIE\n"; return 0; }
            }else{
                fa[x] = y;
                siz[y] += siz[x];
            }
            nx[e1] = e2; pre[e2] = e1;
        }
    } memset(h, -1, sizeof h);
    rep(i, 1, m)
    {
        if(pre[i] == 0)
        {
            int st = edge[i].first; int cur = i;
            while(nx[cur] != 0) cur = nx[cur];
            int ed = edge[cur].second;
            ADD(st, ed, i);
        }
    } dfs(1);
    vector<int> F;
    int cnt = 0;
    repf(i, top, 1)
    {
        int cur = ans[i];
        while(cur)
        {
            cnt++;
            F.push_back(edge[cur].first);
            cur = nx[cur];
        }
    }
    if(cnt != m) { cout << "NIE\n"; return 0; }
    F.push_back(1);
    if(*F.begin() != 1) { cout << "NIE\n"; return 0; }
    cout << "TAK\n";
    for(auto x : F) cout << x << '\n';
    return 0;
}
```
