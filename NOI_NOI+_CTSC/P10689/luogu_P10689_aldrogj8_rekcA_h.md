# P10689 SuperMemo
[P10689 SuperMemo](https://www.luogu.com.cn/problem/P10689)

## 题目大意

维护一个序列，要求支持**区间加/区间反转/区间旋转/插入/删除/求极值**。

## 思路

显然平衡树。这里使用 FHQ-Treap。区间加和区间反转是容易的，打个懒标记就可以了，插入和删除都是平衡树的基本功能，求极值也只需要`pushup`就可以了。唯一不是很板的操作是区间旋转。我们思考区间旋转的本质是什么？就是把操作的那一段区间分成两块，然后调换顺序。怎么分成两块呢？如果 $T \ge y - x + 1$，多出来的那几个循环是没有意义的，可以先对 $T$ 取个模。接着，我们发现，要旋转几次，就是要把**几个后面的字符**移到前面。这样，把操作的区间分裂成两半，然后反过来合并就可以了。

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;

struct Tag{
    ll add = 0;
    int v = 0;
    Tag operator+(const Tag &x)const{
        return {add + x.add,v ^ x.v};
    }
};

struct Info{
    ll s = LLONG_MAX,mn = LLONG_MAX;
    void apply(const Tag &x,int &l,int &r){
        mn += x.add;
        s += x.add;
        if(x.v){
            swap(l,r);
        }
    }
    void pushup(const Info &l,const Info &r){
        mn = s;
        if(l.mn != LLONG_MAX) mn = min(mn,l.mn);
        if(r.mn != LLONG_MAX) mn = min(mn,r.mn);
    }
};

struct fhq_treap{
    mt19937 rnd = mt19937(time(0));
    int tp = 0,root = 0;
    vector<Info> infos;
    vector<Tag> tags;
    vector<int> ls,rs,sz,pri;

    fhq_treap(int maxn,const vector<Info> &a){
        int n = a.size() - 1;
        infos.resize(maxn + 1),tags.resize(maxn + 1),ls.resize(maxn + 1),rs.resize(maxn + 1),sz.resize(maxn + 1),pri.resize(maxn + 1);
        build_cartesian(n,a);
    }

    int newn(const Info &x){
        int p = ++tp;
        infos[p] = x;
        tags[p] = Tag();
        ls[p] = rs[p] = 0;
        sz[p] = 1;
        pri[p] = rnd();
        return p;
    }
    void pushup(int p){
        sz[p] = sz[ls[p]] + sz[rs[p]] + 1;
        infos[p].pushup(infos[ls[p]],infos[rs[p]]);
    }
    void apply(int p,const Tag &x){
        infos[p].apply(x,ls[p],rs[p]);
        tags[p] = tags[p] + x;
    }
    void pushdown(int p){
        if(!p) return;
        if(ls[p]) apply(ls[p],tags[p]);
        if(rs[p]) apply(rs[p],tags[p]);
        tags[p] = Tag();
    }
    void build_cartesian(int n,const vector<Info> &a){
        vector<int> stk;
        stk.push_back(0);
        pri[0] = INT_MIN;
        ls[0] = rs[0] = 0;
        for(int i = 1;i <= n;i++){
            int p = newn(a[i]);
            while(!stk.empty() && pri[stk.back()] > pri[p]){
                stk.pop_back();
            }
            ls[p] = rs[stk.back()];
            rs[stk.back()] = p;
            stk.push_back(p);
        }
        this -> root = rs[0];
        auto dfs = [&](auto &&self,int u) -> void {
            if(!u) return;
            self(self,ls[u]);
            self(self,rs[u]);
            pushup(u);
        };
        dfs(dfs,root);
    }
    pair<int,int> split_kth(int p,int k){
        if(!p) return {0,0};
        pushdown(p);
        if(sz[ls[p]] >= k){
            auto [lft,rit] = split_kth(ls[p],k);
            ls[p] = rit;
            pushup(p);
            return {lft,p};
        }
        else{
            auto [lft,rit] = split_kth(rs[p],k - sz[ls[p]] - 1);
            rs[p] = lft;
            pushup(p);
            return {p,rit};
        }
    }
    tuple<int,int,int> split_range(int l,int r){
        auto [lft,tmp] = split_kth(root,l - 1);
        auto [mid,rit] = split_kth(tmp,r - l + 1);
        return {lft,mid,rit};
    }
    int merge(int p,int q){
        if(!p || !q) return p | q;
        pushdown(p);
        pushdown(q);
        if(pri[p] < pri[q]){
            rs[p] = merge(rs[p],q);
            pushup(p);
            return p;
        }
        else{
            ls[q] = merge(p,ls[q]);
            pushup(q);
            return q;
        }
    }
    void merge4(int p,int q,int a,int b){
        root = merge(merge(merge(p,q),a),b);
    }
    void insert(int k,const Info &x){
        auto [lft,rit] = split_kth(root,k);
        int p = newn(x);
        root = merge(merge(lft,p),rit);
    }
    void update_range(int l,int r,const Tag &x){
        auto [lft,mid,rit] = split_range(l,r);
        apply(mid,x);
        root = merge(merge(lft,mid),rit);
    }
    void erase(int k){
        auto [lft,mid,rit] = split_range(k,k);
        root = merge(lft,rit);
    }
    Info query(int l,int r){
        auto [lft,mid,rit] = split_range(l,r);
        Info res = infos[mid];
        root = merge(merge(lft,mid),rit);
        return res;
    }
};

int main(){
    int n,m;
    cin>>n;
    vector<Info> a(n + 1);
    for(int i = 1;i <= n;i++){
        cin>>a[i].s;
        a[i].mn = a[i].s;
    }
    fhq_treap t(200005,a);
    cin>>m;
    while(m--){
        string opt;
        cin>>opt;
        if(opt[0] == 'A'){
            int x,y,d;
            cin>>x>>y>>d;
            t.update_range(x,y,{d,0});
        }
        else if(opt[0] == 'I'){
            int x,p;
            cin>>x>>p;
            t.insert(x,{p,p});
        }
        else if(opt[0] == 'D'){
            int x;
            cin>>x;
            t.erase(x);
        }
        else if(opt[0] == 'M'){
            int x,y;
            cin>>x>>y;
            cout<<t.query(x,y).mn<<'\n';
        }
        else if(opt == "REVERSE"){
            int x,y;
            cin>>x>>y;
            t.update_range(x,y,{0,1});
        }
        else{
            int x,y,d;
            cin>>x>>y>>d;
            d %= y - x + 1;
            if(d == 0) continue;
            auto [lft,mid,rit] = t.split_range(x,y);
            auto [l,r] = t.split_kth(mid,y - x + 1 - d);
            t.merge4(lft,r,l,rit);
        }
    }
    return 0;
}
```
