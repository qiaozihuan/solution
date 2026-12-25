### [[HAOI2016] 地图](https://www.luogu.com.cn/problem/P3180)

~~为什么这道题没多少人用 dsu on tree~~ 

根据题目给出的信息，我们知道图为仙人掌图，先建出仙人掌再说。

将查询离线到节点上，问题就转化为求一个子树内所有权值 $\leq y$ 且出现次数为偶数/奇数的颜色有多少个。

这种子树数颜色一类统计子树信息的问题可以想到线段树合并，也可以用 dsu on tree 解决，本人写的 dsu on tree。

先处理所有轻儿子的询问，再处理重儿子，保留重儿子的信息，暴力统计轻儿子的颜色，再处理当前节点的询问，用树状数组维护前缀和，桶维护颜色出现次数即可。

ACcode：
```
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define pir pair<ll,ll>
#define ls first
#define rs second
#define mp make_pair
#define mod
#define MAXN 200010
#define MAXM 1000010
#define qmod(x) (x>mod?x-mod:x)
inline ll read(){
    ll x = 0,f = 1;
    char c = getchar();
    while(c < '0'||c > '9'){
        if(c == '-')f = -1;
        c = getchar();
    }
    while(c >= '0'&&c <= '9'){
        x = x*10+c-'0';
        c = getchar();
    }
    return x*f;
}
ll ans[MAXN];
struct node_bit{
    ll s[MAXM];
    ll lowbit(ll x){
        return x & (- x);
    }
    void modify(ll pos, ll val){
        while(pos <= 1e6){
            s[pos] += val;
            pos += lowbit(pos);
        }
    }
    ll query(ll pos){
        ll res = 0;
        while(pos > 0){
            res += s[pos];
            pos -= lowbit(pos);
        }
        return res;
    }
}bit1,bit2;
vector <ll> vec1[MAXN],vec2[MAXN];
ll dfn[MAXN],lst[MAXN],fa[MAXN];
ll scc,stp;
ll n,m,q;


void make_rol(ll st, ll ed){
    ++ scc;
    ll now = st;
    while(now != ed){
        vec2[n + scc].push_back(now);
        now = fa[now];
    }
    vec2[ed].push_back(n + scc);
}


void Tarjan(ll now){
    dfn[now] = lst[now] = ++ stp;
    for(int i = 0;i < vec1[now].size(); ++i){
        ll y = vec1[now][i];
        if(y == fa[now])continue;
        if(!dfn[y]){
            fa[y] = now;
            Tarjan(y);
            lst[now] = min(lst[now], lst[y]);
        }else lst[now] = min(lst[now], dfn[y]);
    }
    for(int i = 0;i < vec1[now].size(); ++i){
        ll y = vec1[now][i];
        if(lst[y] >= dfn[now] && fa[y] != now)make_rol(y, now);
        else if(lst[y] > dfn[now])vec2[now].push_back(y);
    }
}


struct node_qs{
    ll ty,y,id;
};
vector <node_qs> qs[MAXN];
ll col[MAXN],cnt[MAXM];
ll siz[MAXN],son[MAXN];
map <pir, bool> used;


void clear(ll now){
    if(now <= n && cnt[col[now]]){
        if(cnt[col[now]] & 1)bit1.modify(col[now], -1);
        else bit2.modify(col[now], -1);
        cnt[col[now]] = 0;
    }
    for(int i = 0;i < vec2[now].size(); ++i){
        ll y = vec2[now][i];
        clear(y);
    }
}


void insert(ll now){
    if(now <= n){
        if(cnt[col[now]]){
            if(cnt[col[now]] & 1){
                bit1.modify(col[now], -1);
                bit2.modify(col[now], 1);
            }else{
                bit2.modify(col[now], -1);
                bit1.modify(col[now], 1);
            }
        }else bit1.modify(col[now], 1);
        ++ cnt[col[now]];
    }
}


void add(ll now){
    insert(now);
    for(int i = 0;i < vec2[now].size(); ++i){
        ll y = vec2[now][i];
        add(y);
    }
}


void dfs(ll now){
    siz[now] = 1;
    for(int i = 0;i < vec2[now].size(); ++i){
        ll y = vec2[now][i];
        dfs(y);
        siz[now] += siz[y];
        if(siz[y] > siz[son[now]])son[now] = y;
    }
}


void solve(ll now){
    for(int i = 0;i < vec2[now].size(); ++i){
        ll y = vec2[now][i];
        if(y == son[now])continue;
        solve(y);
        clear(y);
    }
    if(son[now])solve(son[now]);
    insert(now);
    for(int i = 0;i < vec2[now].size(); ++i){
        ll y = vec2[now][i];
        if(y == son[now])continue;
        add(y);
    }
    for(int i = 0;i < qs[now].size(); ++i){
        if(qs[now][i].ty == 0)ans[qs[now][i].id] = bit2.query(qs[now][i].y);
        else ans[qs[now][i].id] = bit1.query(qs[now][i].y);
    }
}


int main(){
    n = read(),m = read();
    for(int i = 1;i <= n; ++i)col[i] = read();
    for(int i = 1;i <= m; ++i){
        ll x = read(),y = read();
        if(used[{x,y}])continue;
        used[{x,y}] = used[{y,x}] = true;
        vec1[x].push_back(y);
        vec1[y].push_back(x);
    }
    Tarjan(1);
    dfs(1);
    q = read();
    for(int i = 1;i <= q; ++i){
        ll ty = read(), x = read(),y = read();
        qs[x].push_back({ty, y, i});
    }
    solve(1);
    for(int i = 1;i <= q; ++i)cout << ans[i] << endl;
    return 0;
}			
```
