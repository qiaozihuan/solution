## 前言

大家好，因为我很笨，所以我使用了暴力珂朵莉树。

## Solution

一珂树看起来是保证不了复杂度的。

让我们试试两珂树。

`odt_val` 维护值，`odt_proc` 维护被程序占用的状态。

在值对应的 ODT 里直接维护值连续段，这部分是容易的。

在占用的 ODT 中，值大于 $0$，表示正在被程序 $v$ 占用；值小于 $0$，表示没有被占用，且上一次占用这个位置的程序是 $-v$。

特别地，$v=0$ 时表示这个位置没有被占用过。

定义，以 `odt_val` 为例：

```cpp
struct node_val{
    int l,r;
    mutable int v;
    bool operator<(const node_val &w)const{return l<w.l;}
};set<node_val> odt_val;
```

### 基础操作

基础操作中的 `split`、`assign`、`query` 不多说。

由于占用情况的 ODT 中，我们需要快速判断一个连续段区间的值是否全部等于 $v$ 或者 $-v$。

即快速得到一个区间是否全都被某个程序占用，或全都被某个程序上一次占用。

朴素的扫一遍判断绝对会导致复杂度爆炸。

---

考虑引入 `merge` 操作。

每次 `assign` 后，检查新加入的区间的左右两侧区间，如果存在和当前段值相等的段，则合并这两段。

注意，`merge` 只检查加入的新连续段的左右**两个**连续段，而不检查更多。及时合并也是均摊复杂度的手段之一。

`merge` 的实现，以 `odt_val` 为例。

```cpp
auto merge_l(set<node_val>::iterator it){
    if(it==odt_val.begin()) return it;
    auto itl=it;itl--;
    if(itl->v!=it->v) return it;
    node_val aft=(node_val){itl->l,it->r,it->v};
    odt_val.erase(itl),odt_val.erase(it);
    return odt_val.insert(aft).first;
}

auto merge_r(set<node_val>::iterator it){
    auto itr=it;itr++;
    if(itr==odt_val.end()) return it;
    if(itr->v!=it->v) return it;
    node_val aft=(node_val){it->l,itr->r,it->v};
    odt_val.erase(it),odt_val.erase(itr);
    return odt_val.insert(aft).first;
}

auto merge(set<node_val>::iterator it){return merge_l(merge_r(it));}
```

`merge` 实现后，每次 `assign` 操作结束时调用即可，可以保证任意时刻的 ODT 中不存在冗余段。

---

而上面的判断是否全都是 $v$ 或者 $-v$ 就简单了。

### 写入

先遍历一遍当前 $[l,r]$ 的区间，找到最后一个可以写入的右端点，这部分直接遍历一遍即可。

然后直接进行两次 `assign`，同时把值和占用情况更新。

**注意在查右端点的时候需要额外把切开的区间合并回去，否则会导致后续判定出错。**

```cpp
auto querybelong(int x){return --odt_proc.upper_bound((node_proc){x,0,0});}
bool otheroccupy(int proc,set<node_proc>::iterator it){return it->v>0&&it->v!=proc;}

int getlastpos(int proc,int l,int r){
    auto itr=split_proc(r+1),itl=split_proc(l);
    int pos=-1;
    for(auto it=itl;it!=itr&&!otheroccupy(proc,it);it++) pos=it->r;
    merge(querybelong(l)),merge(querybelong(r+1));
    return pos;
}

int rewrite(int proc,int l,int r,int v){
    int pos=getlastpos(proc,l,r);if(pos==-1) return -1;
    assign_proc(l,pos,proc);
    assign_val(l,pos,v);
    return pos;
}
```

### 删除

删除操作不涉及到 `odt_val` 的修改。

检查 $[l,r]$ 是否全都被 $\mathrm{id}$ 占用即可。

因为我们及时合并了所有区间，所以这部分是简单的。

```cpp
bool remove(int proc,int l,int r){
    auto it=querybelong(l);
    if(it->l<=l&&r<=it->r&&it->v==proc) return assign_proc(l,r,-proc),true;
    return false;
}
```

### 恢复

和删除操作本质相同。

```cpp
bool recover(int proc,int l,int r){
    auto it=querybelong(l);
    if(it->l<=l&&r<=it->r&&it->v==-proc) return assign_proc(l,r,proc),true;
    return false;
}
```

### 查询

分讨一下。

```cpp
pair<int,int> getdata(int x){
    int proc=query_proc(x);
    if(proc<=0) return {0,0};
    return {proc,query_val(x)};
}
```

## Code

:::info[完整代码]
```cpp
#include<bits/stdc++.h>
#define inf 0x3f3f3f3f
#define infll 0x3f3f3f3f3f3f3f3fll
using namespace std;

// ODT-val
struct node_val{
    int l,r;
    mutable int v;
    bool operator<(const node_val &w)const{return l<w.l;}
};set<node_val> odt_val;

auto split_val(int x){
    auto it=odt_val.upper_bound((node_val){x,0,0});it--;
    if(it->l==x) return it;
    auto [l,r,v]=*it;odt_val.erase(it);
    odt_val.insert((node_val){l,x-1,v});
    return odt_val.insert((node_val){x,r,v}).first;
}

auto merge_l(set<node_val>::iterator it){
    if(it==odt_val.begin()) return it;
    auto itl=it;itl--;
    if(itl->v!=it->v) return it;
    node_val aft=(node_val){itl->l,it->r,it->v};
    odt_val.erase(itl),odt_val.erase(it);
    return odt_val.insert(aft).first;
}

auto merge_r(set<node_val>::iterator it){
    auto itr=it;itr++;
    if(itr==odt_val.end()) return it;
    if(itr->v!=it->v) return it;
    node_val aft=(node_val){it->l,itr->r,it->v};
    odt_val.erase(it),odt_val.erase(itr);
    return odt_val.insert(aft).first;
}

auto merge(set<node_val>::iterator it){return merge_l(merge_r(it));}

auto assign_val(int l,int r,int v){
    auto itr=split_val(r+1),itl=split_val(l);
    odt_val.erase(itl,itr);
    return merge(odt_val.insert((node_val){l,r,v}).first);
}

int query_val(int x){
    auto it=odt_val.upper_bound((node_val){x,0,0});it--;
    return it->v;
}

// ODT-process
struct node_proc{
    int l,r;
    mutable int v;
    bool operator<(const node_proc &w)const{return l<w.l;}
};set<node_proc> odt_proc;

auto split_proc(int x){
    auto it=odt_proc.upper_bound((node_proc){x,0,0});it--;
    if(it->l==x) return it;
    auto [l,r,v]=*it;odt_proc.erase(it);
    odt_proc.insert((node_proc){l,x-1,v});
    return odt_proc.insert((node_proc){x,r,v}).first;
}

auto merge_l(set<node_proc>::iterator it){
    if(it==odt_proc.begin()) return it;
    auto itl=it;itl--;
    if(itl->v!=it->v) return it;
    node_proc aft=(node_proc){itl->l,it->r,it->v};
    odt_proc.erase(itl),odt_proc.erase(it);
    return odt_proc.insert(aft).first;
}

auto merge_r(set<node_proc>::iterator it){
    auto itr=it;itr++;
    if(itr==odt_proc.end()) return it;
    if(itr->v!=it->v) return it;
    node_proc aft=(node_proc){it->l,itr->r,it->v};
    odt_proc.erase(it),odt_proc.erase(itr);
    return odt_proc.insert(aft).first;
}

auto merge(set<node_proc>::iterator it){return merge_l(merge_r(it));}

auto assign_proc(int l,int r,int v){
    auto itr=split_proc(r+1),itl=split_proc(l);
    odt_proc.erase(itl,itr);
    return merge(odt_proc.insert((node_proc){l,r,v}).first);
}

auto querybelong(int x){return --odt_proc.upper_bound((node_proc){x,0,0});}
int query_proc(int x){return querybelong(x)->v;}

bool otheroccupy(int proc,set<node_proc>::iterator it){return it->v>0&&it->v!=proc;}

int getlastpos(int proc,int l,int r){
    auto itr=split_proc(r+1),itl=split_proc(l);
    int pos=-1;
    for(auto it=itl;it!=itr&&!otheroccupy(proc,it);it++) pos=it->r;
    merge(querybelong(l)),merge(querybelong(r+1));
    return pos;
}

// main
int n,m,q;

int rewrite(int proc,int l,int r,int v){
    int pos=getlastpos(proc,l,r);if(pos==-1) return -1;
    assign_proc(l,pos,proc);
    assign_val(l,pos,v);
    return pos;
}

bool remove(int proc,int l,int r){
    auto it=querybelong(l);
    if(it->l<=l&&r<=it->r&&it->v==proc) return assign_proc(l,r,-proc),true;
    return false;
}

bool recover(int proc,int l,int r){
    auto it=querybelong(l);
    if(it->l<=l&&r<=it->r&&it->v==-proc) return assign_proc(l,r,proc),true;
    return false;
}

pair<int,int> getdata(int x){
    int proc=query_proc(x);
    if(proc<=0) return {0,0};
    return {proc,query_val(x)};
}

int main(){
    cin.tie(0)->sync_with_stdio(false);
    
    cin>>n>>m>>q;

    odt_val.insert((node_val){1,m+1,0});
    odt_proc.insert((node_proc){1,m+1,0});

    while(q--){
        int opt;cin>>opt;
        if(opt==0){
            int proc,l,r,v;cin>>proc>>l>>r>>v;
            cout<<rewrite(proc,l,r,v)<<"\n";
        }else if(opt==1){
            int proc,l,r;cin>>proc>>l>>r;
            cout<<(remove(proc,l,r)?"OK":"FAIL")<<"\n";
        }else if(opt==2){
            int proc,l,r;cin>>proc>>l>>r;
            cout<<(recover(proc,l,r)?"OK":"FAIL")<<"\n";
        }else if(opt==3){
            int x;cin>>x;
            auto [p1,p2]=getdata(x);
            cout<<p1<<" "<<p2<<"\n";
        }
    }
    
    # ifdef TakanashiHoshino
    cerr<<"\n\033[1;38;2;234;200;225mUsed time: "<<clock()*1.0/CLOCKS_PER_SEC<<"s.\033[0m\n";
    # endif
    return 0;
}
```
:::
