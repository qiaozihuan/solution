考虑先找出最大的 $a$，这个为 $A$。

那么贪心就是先让他把 $b_i\le a_A$ 的砍了，还有 $b_i>a_A$ 的没法打死。

如果这其中还有一个人能给 $A$ 干了，那很好。

但是假设有一个 $B$ 能给 $A$ 干了，但是被 $A$ 先干了，并且没人干得了 $B$。

我们让 $A$ 留一手，然后 $B$ 就要被干掉。

然后还有 $B$ 留 $C$ 一手之类的。

我们把当前关注的这个人称为钦定点。

考虑线段树维护。

建出值域线段树。

维护区间 $\max a$，以及 $\max a$ 对应的 $b$，区间生物个数，以及更换钦定点的链（我们需要链头攻击 $amax$ 和链尾防御 $bmin$）。

如果 $amax_{ls}\ge amax_{rs}$ 此时右边子树没什么用。

否则如果 $amax_{ls}<bmin_{rs}$，此时发现左边没法打过右边链尾，没法接上。左边没用。

否则左边是能接上链的（左边接在右边链的尾）。

如此维护链。

如何查询。设全局最大攻击为 $\{a,b\}$。

如果在防御 $<b$ 的里面，链头能把 $\{a,b\}$ 打死，那么可以降低钦定点的防御，更优。所以 $b$ 变成 $[0,b)$ 的链尾防御力。（注意这里 $a,b$ 就可能不是配对的了）

然后在防御力 $>a$（打不死的）里面，如果这些的最大防御力 $\ge b$，此钦定点可以死亡。存活数量是防御力 $>a$ 的人数。

否则存活数量是防御力 $>a$ 的人数 $+[b\le a]$。（注意 $b$ 可能变化过）这样写的原因是此时钦定点死不了，因此如果 $b\le a$，则钦定点没有被在“防御力 $>a$ 的人数”这里统计。
```cpp
int getans(){
    int b = t[root].v.maxa[1];
    value lb = query(root, 0, u, 0, b - 1);//防御 < b
    if(! lb.ign && lb.amax >= b) b = lb.bmin;//能打过，换一个钦定点
    value ra = query(root, 0, u, t[root].v.maxa[0] + 1, u);//防御大于 a，当前钦定点打不了的
    if(! ra.ign && ra.maxa[0] >= b) return ra.cnt;//当前钦定点能被那些打死
    return ra.cnt + (b <= t[root].v.maxa[0]);
}
```
:::success[code]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn = 4e5 + 10;
int a[maxn], b[maxn], u;
struct value{
    bool ign;
    int amax, cnt, bmin;//amax 链头，bmin 链尾
    array <int, 2> maxa;
    value(bool x = 1){ign = x, cnt = 0;}
    value(bool x, int am, int cn, int bm, array <int, 2> mm){ign = x, amax = am, cnt = cn, bmin = bm, maxa = mm;}
    friend value operator * (value a, value b){
        if(b.ign) return a;
        if(a.ign) return b;
        value c(0);
        if(a.amax >= b.amax) c = a, c.cnt += b.cnt;
        else if(a.amax < b.bmin) c = b, c.cnt += a.cnt;// a 连末端都打不过，废物
        else c.amax = b.amax, c.bmin = a.bmin, c.cnt = a.cnt + b.cnt;
        c.maxa = max(a.maxa, b.maxa);
        return c;
    }
};
map <int, multiset <int>> mp;
struct node{
    int ls, rs;
    value v;
}t[maxn * 16];
int root, tot;
void up(int id){t[id].v = t[t[id].ls].v * t[t[id].rs].v;}
void insert(int &id, int l, int r, int pos, value v){
    if(l > pos || pos > r) return;
    if(! id) id = ++tot;
    if(l == r) return t[id].v = v, void();
    int mid = (l + r) >> 1;
    insert(t[id].ls, l, mid, pos, v);
    insert(t[id].rs, mid + 1, r, pos, v);
    up(id);
}
value query(int id, int l, int r, int ql, int qr){
    if(! id) return value(1);
    if(l > qr || ql > r) return value(1);
    if(ql <= l && r <= qr) return t[id].v;
    int mid = (l + r) >> 1;
    return query(t[id].ls, l, mid, ql, qr) * query(t[id].rs, mid + 1, r, ql, qr);
}
int getans(){
    int b = t[root].v.maxa[1];
    value lb = query(root, 0, u, 0, b - 1);//防御 < b
    if(! lb.ign && lb.amax >= b) b = lb.bmin;//能打过，换一个钦定点
    value ra = query(root, 0, u, t[root].v.maxa[0] + 1, u);//防御大于 a，当前钦定点打不了的
    if(! ra.ign && ra.maxa[0] >= b) return ra.cnt;//当前钦定点能被那些打死
    return ra.cnt + (b <= t[root].v.maxa[0]);
}
int tmp[maxn * 4];
#define endl '\n'
signed main(){
    ios::sync_with_stdio(0);cin.tie(0);
    // freopen(".in", "r", stdin);
    // freopen(".out", "w", stdout);
    int n, q;
    cin >> n >> q;
    set <int> stb;
    t[0].v = value(1);
    for(int i = 1; i <= n; i++){
        cin >> a[i] >> b[i];
        tmp[++u] = a[i];
        tmp[++u] = b[i];
        stb.insert(b[i]);
    }
    vector <array <int, 3>> qr;
    while(q--){
        int v, x, y;
        cin >> v >> x >> y;
        qr.push_back({v, x, y});
        tmp[++u] = x;
        tmp[++u] = y;
    }
    sort(tmp + 1, tmp + u + 1);
    u = unique(tmp + 1, tmp + u + 1) - tmp - 1;
    for(int i = 1; i <= n; i++){
        a[i] = lower_bound(tmp + 1, tmp + u + 1, a[i]) - tmp;
        b[i] = lower_bound(tmp + 1, tmp + u + 1, b[i]) - tmp;
        mp[b[i]].insert(a[i]);
    }
    for(auto i : stb){
        i = lower_bound(tmp + 1, tmp + u + 1, i) - tmp;
        insert(root, 0, u, i, value(0, *mp[i].rbegin(), mp[i].size(), i, {*mp[i].rbegin(), i}));
    }
    cout << getans() << endl;
    for(auto [v, x, y] : qr){
        int i;
        x = lower_bound(tmp + 1, tmp + u + 1, x) - tmp;
        y = lower_bound(tmp + 1, tmp + u + 1, y) - tmp;
        i = b[v];
        mp[b[v]].erase(mp[b[v]].find(a[v]));
        if(mp[i].size()) insert(root, 0, u, i, value(0, *mp[i].rbegin(), mp[i].size(), i, {*mp[i].rbegin(), i}));
        else insert(root, 0, u, i, value(1));
        a[v] = x, b[v] = y;
        i = b[v];
        mp[b[v]].insert(a[v]);
        insert(root, 0, u, i, value(0, *mp[i].rbegin(), mp[i].size(), i, {*mp[i].rbegin(), i}));
        cout << getans() << endl;
    }
    return 0;
}
/*
あぁ——神を信じる清き人よ，
あぁ——聞き届けましょう告解を，
さあ——罪の懺悔を始めましょう，
さあ——御心のままおのれのすべて受け入れて，
暴食 憤怒 強欲…すべてをわたしが赦しましょう，
あなただけに唱える 讃美歌にのせて，
·    ·    ·    ·，Loading……Start！
迷える子羊よあなたの罪を懺悔なさい，
今なら全てをお許しいたしましょう，
*/
```
:::
