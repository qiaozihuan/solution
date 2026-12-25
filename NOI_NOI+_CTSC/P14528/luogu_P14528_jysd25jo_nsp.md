~~纸张沙比做法，需要卡常。~~

---

对于 $l,r,H$ 询问，找出区间 $[l,r]$ 中最靠前的大于等于 $H$ 的位置 $lf$ 和最后一个大于等于 $H$ 的位置 $rf$。如果找不到，先把 $H$ 赋值成 $[l,r]$ 中的最大值。

对于一个 $[lf,rf]$，我们需要求出 $\displaystyle \sum_{i = lf}^{rf} \max(0,H - a_i)$。只需要维护一颗主席树即可求出 $lf,rf$ 和上述求和值，只需要将 $a_i$ 都先放入主席树然后从大到小一个一个删除即可。

然后我们发现 $[l,lf-1]$ 和 $[rf+1,r]$ 这两段区间对答案的贡献与 $H$ 无关，是可以预处理的。以 $[l,lf-1]$ 区间为例，可以先预处理出位置 $i$ 后的第一个比它大的位置 $x_i$，在求 $[l,lf-1]$ 之间的贡献时维护一个初始指向 $l$ 的指针 $p$，每次先求出 $[p,x_p]$ 之间的贡献后让 $p$ 跳到 $x_p$，重复上述操作直到 $p$ 跳到 $lf$ 为止。这一步可以用倍增预处理优化。$[rf+1,r]$ 的处理方法类似，

代码很冗长，并且需要轻微卡常。

:::info[代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define ull unsigned long long
#define N 500010
#define INF 0x3f3f3f3f3f3fll
#define MAXN 0x3f3f3f3f
#define lowbit(x) (x&-x)
#define pii pair<int,int>
#define cpx complex<double>
#define poly vector<ll>
ll a[N],s[N];
#define sol(x,y) (a[x]>a[y]?x:y)
int n,rt[N],lqn = 0,d[N],q,t;ll lastans;
int lg[N],st[20][N];
int find_max(int l,int r){int x = lg[r-l+1];return sol(st[x][l],st[x][r-(1<<x)+1]);}

struct addi{ll val;int pos;}b[N];bool cmp(addi n1,addi n2){return n1.val < n2.val;}
int fl[N][19],fr[N][19],sta[N],*top;
ll hl[N][19],hr[N][19];
struct segment_tree{int lson[N<<5],rson[N<<5],lq[N<<5],rq[N<<5];
    struct node{
        int cnt;ll sum;int ln = MAXN,rn = -MAXN;
        node operator+(node n1){return node{cnt+n1.cnt,sum+n1.sum,min(ln,n1.ln),max(n1.rn,rn)};}
    }tree[N<<5];
    void build(int x,int l,int r){node &now = tree[x];lq[x] = l,rq[x] = r;
        if(l == r){now.cnt = 1,now.sum = a[lq[x]];return ;}
        lson[x] = ++lqn,rson[x] = ++lqn;
        int mid = l + (r - l >> 1);build(lson[x],l,mid),build(rson[x],mid+1,r);
        now = tree[lson[x]] + tree[rson[x]];
    }
    void update(int x,int from,int pos){node &now = tree[x],&base = tree[from];lq[x] = lq[from],rq[x] = rq[from];
        if(lq[x] == rq[x]){now.cnt = 0,now.sum = 0;now.ln = now.rn = lq[x];return ;}
        if(pos <= rq[lson[from]])rson[x] = rson[from],lson[x] = ++lqn,update(lson[x],lson[from],pos);
        else lson[x] = lson[from],rson[x] = ++lqn,update(rson[x],rson[from],pos);
        now = tree[lson[x]] + tree[rson[x]];
    }
    node query(int x,int l,int r){
        if(l <= lq[x] && rq[x] <= r)return tree[x];
        if(r <= rq[lson[x]])return query(lson[x],l,r);
        if(l >= lq[rson[x]])return query(rson[x],l,r);
        return query(lson[x],l,r) + query(rson[x],l,r);
    }
}sgt;

// 主函数
int main(){
    for(int i = 2;i < N;++i)lg[i] = lg[i>>1] + 1;
    ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
    cin >> n >> q >> t;
    for(int i = 1;i <= n;++i){st[0][i] = i;
        cin >> a[i],s[i] = s[i-1] + a[i],d[i] = i;
        b[i].pos = i,b[i].val = a[i];
    }
    for(int gap = 1;(1<<gap) <= n;++gap){
        for(int i = 1;i + (1<<gap) - 1 <= n;++i)st[gap][i] = sol(st[gap-1][i],st[gap-1][i+(1<<gap-1)]);
    }
    sgt.build(rt[n] = lqn = 1,1,n);
    a[n+1] = a[0] = INF;
    // 预处理
    top = sta;for(int i = 1;i <= n+1;++i){while(sta != top && a[*top] < a[i])fr[*top][0] = i,--top;*(++top) = i;}
    top = sta;for(int i = n;i >= 0;--i){while(sta != top && a[*top] < a[i])fl[*top][0] = i,--top;*(++top) = i;}
    for(int i = 0;i <= 18;++i)fr[n+1][i] = n+1,fl[0][i] = 0;
    for(int i = n;i >= 1;--i){hr[i][0] = (fr[i][0] - i - 1) * a[i] - (s[fr[i][0]-1] - s[i]);
        for(int x = 1;x <= 18;++x)fr[i][x] = fr[fr[i][x-1]][x-1],hr[i][x] = hr[fr[i][x-1]][x-1] + hr[i][x-1];
    }
    for(int i = 1;i <= n;++i){hl[i][0] = (i - 1 - fl[i][0]) * a[i] - (s[i-1] - s[fl[i][0]]);
        for(int x = 1;x <= 18;++x)fl[i][x] = fl[fl[i][x-1]][x-1],hl[i][x] = hl[fl[i][x-1]][x-1] + hl[i][x-1];
    }
    sort(b+1,b+n+1,cmp);
    for(int i = n;i >= 1;--i)sgt.update(rt[i-1] = ++lqn,rt[i],b[i].pos);
    ll allans = 0;
    while(q--){ll l,r,H;cin >> l >> r >> H;l = (l ^ t*lastans),r = (r ^ t*lastans),H = (H ^ t*lastans);
        H = min(H,a[find_max(l,r)]);
        int brt = lower_bound(b+1,b+n+1,addi{H},cmp) - b - 1;
        auto bt = sgt.query(rt[brt],l,r);int lf = bt.ln,rf = bt.rn;ll nowans = 0;
        if(lf != MAXN){
            bt.cnt -= (lf - l + r - rf);
            bt.sum -= (s[lf-1] - s[l-1] + s[r] - s[rf]);
            nowans = bt.cnt * H - bt.sum;
        }else lf = r,rf = l;
        for(int i = 18;i >= 0;--i){if(fr[l][i] > lf)continue;nowans += hr[l][i],l = fr[l][i];}
        for(int i = 18;i >= 0;--i){if(fl[r][i] < rf)continue;nowans += hl[r][i],r = fl[r][i];}
        lastans = nowans;allans ^= nowans;
    }
    cout << allans;
    return 0;
}
```
:::
