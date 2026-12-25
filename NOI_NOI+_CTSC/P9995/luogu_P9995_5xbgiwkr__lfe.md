# [Ynoi2000] rspcn
Ynoi好难写，调了好久。

## Solution
考虑操作过程中序列的形态，发现序列一定被分成了若干个有序的段，每个段相对独立，而我们需要实现跨段的操作，所以想到用 ODT 维护连续段。

接下来我们发现，每次操作就是对其范围内的一些段做值域上的归并，维护有序数列的归并，不难想到线段树合并，而对于操作包含的不完整的段，自然有线段树分裂拆分区间。

于是现在我们每次操作就是选定了若干个连续的完整段，在 ODT 上合并就完成了排序操作。

下面我们考虑查询，发现每次查询就是问序列 $a$ 的一个前缀中出现了多少个新的数值。而对于给定的序列 $a$，我们将其中第一次出现某个数值的位置记为 $1$，其余位置记为 $0$，得到一个 $01$ 序列。不难发现其中 $1$ 的总数是不变的，而我们要维护这些 $1$ 的流向。具体地，我们想要知道这些 $1$ 都分布在哪些段上。我们发现可以将这些 $1$ 记录到线段树的节点上，这样他们就可以跟随分裂合并，流向各自所在的段。

而对于前缀查询，显然我们还需要 BIT 维护一个动态的前缀和。实现上，为了更好地维护插入和删除，我们可以直接将线段上 $1$ 的数量插入到 BIT 上线段的右端点位置。

时间复杂度 $O(n\log n)$。

(更多实现细节可以看代码，写了注释。

参考了@[Otomachi_Una_](https://www.luogu.com.cn/user/248400) 大佬封装结构体的写法，真的很好用QAQ，要不然写的特别乱调不了一点。
## Code
```cpp
// 想整个都看的建议 main -> Segtree -> ODT
#include<bits/stdc++.h>
using namespace std;
const int N = 1e6 + 9;
const int inf = 0x7f7f7f7f;
int n, m, ans, a[N], vis[N];
namespace fastio{
    inline int read(){
        int res = 0; char c = getchar();
        while(!isdigit(c)) c = getchar();
        while(isdigit(c))
            res = (res<<3) + (res<<1) + (c^48),
            c = getchar();
        return res;
    }
    inline void write(int x){
        if(x>=10) write(x/10);
        putchar(x%10+'0');}
}using namespace fastio;

struct BIT{
    int t[N]; inline int lb(int x){ return x&-x;}
    inline void add(int loc, int val)
    {while(loc<=n) t[loc] += val, loc += lb(loc);}
    inline int query(int loc, int res=0)
    {while(loc) res += t[loc], loc -= lb(loc); return res;}
}B;

struct Segtree{
    // 这里除了 split 有点不一样，其他都是常规操作
    #define now t[p]
    #define nxt t[x]
    #define lp son[0]
    #define rp son[1]
    int tot, top, bin[N*23]; // 空点桶
    struct node{ int son[2], cnt, app; // cnt : 值的数量 app : 第一次出现的数量
    node(){ lp=rp=cnt=app=0;}}t[N*23];
    inline int get(){return top ? bin[top--] : ++tot;}
    inline void del(int p){bin[++top]=p, now.lp=now.rp=now.cnt=now.app=0;}
    inline void up(int p){
        now.cnt = t[now.lp].cnt + t[now.rp].cnt;
        now.app = t[now.lp].app + t[now.rp].app;
    }
    inline void add(int &p, int pos, int l=1, int r=n){
        if(!p) p = get();
        if(l==r){
            now.app = !vis[l]; // 这里更新 app
            now.cnt = vis[l] = 1; return;
        }int mid = l + r >> 1;
        if(pos<=mid) add(now.lp, pos, l, mid);
        else add(now.rp, pos, mid+1, r); up(p);
    }
    inline int merge(int x, int y, int l=1, int r=n){
        if(!x || !y) return x + y;
        if(l==r){
            t[x].cnt += t[y].cnt;
            t[x].app |= t[y].app;
            del(y); return x;
        }int mid = l + r >> 1;
        t[x].lp = merge(t[x].lp, t[y].lp, l, mid);
        t[x].rp = merge(t[x].rp, t[y].rp, mid+1, r);
        up(x); del(y); return x;
    }

    // 注意这里 split 记录了 opt 类型，之后会解释
    inline void split(int p, int &x, int k, bool opt, int l=1, int r=n){
        if(!p) return; if(!x) x = get();
        if(l==r){
            nxt.cnt = now.cnt - k; now.cnt = k;
            if(opt) swap(now.app, nxt.app); return;
            // 如果是倒序，取前段
        }
        int cnt = t[now.lp].cnt, mid = l + r >> 1;
        if(k<cnt) split(now.lp, nxt.lp, k, opt, l, mid);
        if(k>cnt) split(now.rp, nxt.rp, k-cnt, opt, mid+1, r);
        else swap(now.rp, nxt.rp);  up(p); up(x);
    }
    inline int query(int p, int k, bool opt, int l=1, int r=n){
        if(k==0) return 0;
        if(l==r){return opt ? (k==now.cnt && now.app) : now.app;}
        int mid = l + r >> 1;
        if(t[now.lp].cnt<=k) return t[now.lp].app +
        query(now.rp, k-t[now.lp].cnt, opt, mid+1, r);
        else return query(now.lp, k, opt, l, mid);
    }
    #undef now
    #undef nxt
}T;

struct ODT{
    // 这里是 ODT 上线段的信息
    #define segl first.first // 线段左端点
    #define segr first.second // 线段右端点
    #define segid second.first // 线段上挂的线段树的根节点
    #define segopt second.second // 线段是 0:降序 / 1:升序
    typedef pair<pair<int, int>, pair<int, bool>> seg; multiset<seg> s;
    
    // 这里是 ODT 常规的取线段操作
    inline auto get_seg(int loc){return loc>n ?
    s.end() : --s.upper_bound({{loc, inf}, {0, 0}});}

    // 一些小封装，方便插入删除线段的同时更新 BIT
    inline void insert(int l, int r, int id, bool opt)
    {B.add(r, T.t[id].app), s.insert({{l, r}, {id, opt}});}
    inline void insert(seg it)
    {insert(it.segl, it.segr, it.segid, it.segopt);}
    inline void erase(set<seg>::iterator it)
    {B.add(it->segr, -T.t[it->segid].app), s.erase(it);}

    // 线段分裂
    inline void split(set<seg>::iterator it, int pos){
        // it : 当前线段, pos : 分裂后右侧线段的起点
        B.add(it->segr, -T.t[it->segid].app);
        // 这里的次序要先更新 BIT，因为下面这棵树会分裂，app值会变
        int root = 0; seg L = *it, R = *it;
        if(it->segopt) T.split(it->segid, root, pos-it->segl, 0), R.segid = root;
        // 如果是升序线段，保留 pos 前的，后面的裂出来成为右侧线段
        else T.split(it->segid, root, it->segr-pos+1, 1), L.segid = root;
        // 否则，右侧线段需要的是当前线段的较小的一部分，所以把较大的裂下来做左侧线段
        L.segr = pos - 1, R.segl = pos; // 因为是继承的当前线段，所以还要改一下端点
        insert(L); insert(R); s.erase(it);
    }
    // 排序
    inline void sort(int l, int r, bool opt){ // opt = 1:up, 0:down
        if(l==r) return;
        auto L = get_seg(l); if(L->segl!=l) split(L, l);
        auto R = get_seg(r); if(R->segr!=r) split(R, r+1);
        // 如果不是完整的段，split
        L = get_seg(l), R = get_seg(r+1); // 这里要加 1 —————
        int root = L -> segid;
        auto it = next(L); erase(L);
        // 这里为了方便先手动穿 L 的衣服(
        while(it!=R){ // 遍历覆盖的段
            B.add(it->segr, -T.t[it->segid].app);
            root = T.merge(root, it->segid);
            s.erase(prev(++it)); // 次序好像还挺重要的?
        }insert(l, r, root, opt); // 最后不要忘了放回去
    }
    inline int query(int pos){
        int res = 0, root = 0; auto it = get_seg(pos);
        if(it!=s.begin()) res += B.query(prev(it)->segr);
        // 要判断左边还有没有
        // 然后我们遇到了不完整的段，但不太想在分裂合并一次，所以这里写了个查询函数
        int k = pos - it->segl + 1, len = it->segr - it->segl + 1;
        // k:要前多少个，len:这个线段的长度
        if(it->segopt) return res + T.query(it->segid, k, 0);
        else return res + T.t[it->segid].app - T.query(it->segid, len-k, 1);
        // 还是要分类讨论啊
        // 这里需要在 query 上加上 opt=0/1
        // 想象一下下面的情况
        // [ 1 ](up) [ 2 2 ](down)
        // 如果询问的是第二个段只要一个
        // 如果不加 opt=1 我们会取到 pos=3 的 2
        // 但是我们会把它认成 pos=2 的 2
        // 觉得它是第一次出现的，然后容斥掉
        // 本质上还是要前半段还是后半段的问题
    }
}O;
int main(){
    // T : Segtree // O : ODT
    n = read(), m = read();
    for(register int i=1,temp=0; i<=n; ++i,temp=0) // temp = 0 !!! 才能动态开点(树根)
        T.add(temp, a[i]=read()), O.insert(i, i, temp, 1);
        // 开始这里我们让他们每个人占一段，升降无所谓
    for(register int i=1,l,r,x; i<=m; ++i){
        l = read(), r = read(), x = read();
        l ^= ans, r ^= ans, x ^= ans;
        O.sort(min(l,r), max(l,r), l<=r);
        write(ans=O.query(x)); putchar('\n');
    }
return 0;}
```
[数据生成器](https://www.luogu.com.cn/paste/arkjqv8l)


[没有注释的代码]()
