[题目传送门](https://www.luogu.com.cn/problem/P10284)

### 思路
下面视 $n,q$ 同阶。

这道题主要是有两个 Trick：插入标记回收和平衡树有交合并。

插入标记回收说的是，将询问离线下来扫描线，在 $l$ 处向平衡树中插入标记与其余标记一起处理，在 $r$ 处取出标记回答询问。

现在问题是怎么维护标记的平衡树。每次操作形如在 $0$ 处把平衡树分裂，然后左侧加 $a_i$，右侧减 $a_i$ 后合并。发现合并时有交，考虑怎么处理。

一种方法是取出两个平衡树中的最小值加到新平衡树里，另一种是确定其中一个平衡树为根，将左右儿子分别与另一个平衡树按照这个根分裂的两个平衡树合并（可以参照我的写法）。通过势能分析，发现这样总复杂度是 $O(n\log^2 n)$ 的。

于是开心地去写代码，发现 T 飞了。

具体发生了什么？你发现由于存在很多相同的值，平衡树有交合并复杂度退化成 $O(n^2)$。

因此，我们使用并查集去维护相同的值。在平衡树有交合并时，将与根相同的值并起来，这样可以通过此题。
### 代码
```
#include <bits/stdc++.h>
using namespace std;
#define INF 0x3f3f3f3f3f3f3f3fll
#define IINF 0x3f3f3f3f
#define DINF 100000
#define ll long long
#define sc scanf
#define pr printf
#define v1 first
#define v2 second
#define lowbit(x) ((x)&(-(x)))
const int N=2e5+5;
mt19937 wtr(time(0));
namespace dsu {
    int fa[N];
    void init(int n) {
        for (int i=1; i <= n; i++)fa[i]=i;
    }
    int find(int x) {
        return (fa[x]==x)?x:(fa[x]=find(fa[x]));
    }
    void merge(int x,int y) {
        int fax=find(x),fay=find(y);
        if (fax==fay)return;
        fa[fax]=fay;
    }
}
namespace fhq {
#define ls(x) p[x].l
#define rs(x) p[x].r
    struct node {
        ll va;
        int l,r,fa;
        int key;
    }p[N];
    ll tg[N];
    void push_up(int k) {
        if (ls(k))p[ls(k)].fa=k;
        if (rs(k))p[rs(k)].fa=k;
    }
    int new_node(ll va,int tot) {
        // ++tot;
        p[tot].va=va;
        p[tot].l=p[tot].r=0;
        p[tot].key=wtr();
        p[tot].fa=0;
        tg[tot]=0;
        return tot;
    }
    void push_tg(int k,ll va) {
        if (!k)return;
        p[k].va+=va;
        tg[k]+=va;
    }
    void push_down(int k) {
        if (!tg[k])return;
        push_tg(ls(k),tg[k]);
        push_tg(rs(k),tg[k]);
        tg[k]=0;
    }
    int merge(int x,int y) {
        if (!x||!y)return x|y;
        if (p[x].key>=p[y].key) {
            push_down(x);
            rs(x)=merge(rs(x),y);
            push_up(x);
            return x;
        }
        else {
            push_down(y);
            ls(y)=merge(x,ls(y));
            push_up(y);
            return y;
        }
    }
    void split(int k,int &x,int &y,ll va) {
        if (!k){x=y=0;return;}
        push_down(k);
        if (p[k].va<=va) {
            x=k;
            split(rs(k),rs(x),y,va);
            push_up(x);
        }
        else {
            y=k;
            split(ls(k),x,ls(y),va);
            push_up(y);
        }
    }
    void insert(int &rt,ll va,int tot) {
        int x,y;
        split(rt,x,y,va);
        rt=merge(x,merge(new_node(va,tot),y));
    }
    void get_tr(int k,const int nm) {
        if (!k)return;
        dsu::merge(k,nm);
        get_tr(ls(k),nm);
        get_tr(rs(k),nm);
    }
    int join(int x,int y) {
        if (!x||!y)return x|y;
        if (p[x].key<p[y].key)swap(x,y);
        int l,r,tp;
        push_down(x);
        split(y,l,r,p[x].va);
        split(l,l,tp,p[x].va-1);
        get_tr(tp,x);
        ls(x)=join(ls(x),l);
        rs(x)=join(rs(x),r);
        push_up(x);
        return x;
    }
    ll get_va(int x) {
        if (p[x].fa)get_va(p[x].fa);
        push_down(x);
        return p[x].va;
    }
    void print(int k) {
        if (!k)return;
        print(ls(k));
        cout << p[k].va << " ";
        print(rs(k));
    }
}
#define db(rt) fhq::print(rt),puts("")
int a[N];
vector<int> qr[N];
vector<pair<int,int>> ins[N];
ll ans[N];
int main() {
    int n;
    sc("%d",&n);
    for (int i=1; i <= n; i++)
        sc("%d",&a[i]);
    int q;
    sc("%d",&q);
    for (int i=1; i <= q; i++) {
        int l,r,x;
        sc("%d%d%d",&l,&r,&x);
        qr[r].push_back(i);
        ins[l].push_back({i,x});
    }
    dsu::init(q);
    int rt=0;
    for (int i=1; i <= n; i++) {
        for (auto y:ins[i])fhq::insert(rt,y.v2,y.v1);
        int x,y;
        fhq::split(rt,x,y,0);
        fhq::push_tg(x,a[i]);
        fhq::push_tg(y,-a[i]);
        rt=fhq::join(x,y);
        for (auto yy:qr[i])ans[yy]=fhq::get_va(dsu::find(yy));
    }
    for (int i=1; i <= q; i++)pr("%lld\n",ans[i]);
    return 0;
}
```
