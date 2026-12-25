[题目传送门](/problem/P8496)

纯线段树题解。

考虑对每一个序列维护一个权值线段树，1、2 操作就解决了。四操作也不难，就是个线段树合并板子。

但是 3 操作比较麻烦。考虑如果只查询一个序列的情况：

- 走到一个结点，判断这个结点的左儿子代表的这段值域的数个数，是否大于整个查询元素数和的一半；
- 如果是，递归求出左儿子的答案并返回；
- 否则，类似地去询问右儿子；
- 如果右儿子也不满足，返回 -1，因为不可能有数达到要求。

写成代码就是这样：

```cpp
// 指针请谅解，能看懂即可
// l是查询序列的元素数/2
long long l;
int query(pnode p,int L,int R) {
    if (R-L==1) return L;
    int mid{L+R>>1};
    if (p->l->sz>l) {
        return query(p->l,L,mid);
    }
    else if (p->r->sz>l) {
        return query(p->r,mid,R);
    }
    else return -1;
}
```

现在我们要查询多个序列的答案，其实不需要完整的合并这些线段树，只需要知道这条查询路径上的信息即可。

所以我们可以一边查询，一边求出这些线段树当前结点的信息。

也就是说，把上面对指针 `p` 的操作都变为对所有查询序列的指针操作，像这样：

```cpp
// 这种时候就非递归更好写了
// parse存储所有查询序列对应的那些指针，l同上
vector<pnode> parse;
long long l;
int query(int L,int R) {
    while (true) {
        if (R-L==1) return L;
        long long lsz{0},rsz{0};
        for (auto p:parse)
            lsz+=p->l->sz,rsz+=p->r->sz;
        int mid{L+R>>1};
        if (lsz>l) {
            for (auto& p:parse)
                p=p->l;
            R=mid;
        }
        else if (rsz>l) {
            for (auto& p:parse)
                p=p->r;
            L=mid;
        }
        else return -1;
    }
}
```

复杂度 $O(m\log n)$。

如此，我们再用链表维护一下实际的序列，这道题就结束了。

```cpp
#include <bits/stdc++.h>
using namespace std;
inline int read() {
    char c;int x,f{0};
    do x=(c=getchar())^48;
    while (!isdigit(c)&&c!='-');
    if (x==29) x=0,f=-1;
    while (isdigit(c=getchar()))
        x=(x<<3)+(x<<1)+(c^48);
    return (x^f)-f;
}
// 动态开点线段树板子
typedef struct tnode {
    tnode *l,*r;
    int sz;
}* pnode;
pnode nil{new tnode{0,0,0}};
void check(pnode& p){if(p==nil)p=new tnode{nil,nil,0};}
void Insert(pnode& p,int k,int v,int cnt) {
    check(p);
    p->sz+=v;
    if (cnt==1) return;
    int cp{cnt>>1};
    if (k<=cp) Insert(p->l,k,v,cp);
    else Insert(p->r,k-cp,v,cnt-cp);
}
void merge(pnode& p,pnode q) {
    if (q==nil) return;
    if (p==nil) {p=q;return;}
    p->sz+=q->sz;
    merge(p->l,q->l);merge(p->r,q->r);
    delete q;
}
vector<pnode> parse;
long long l;
int query(int L,int R) {
    while (true) {
        if (R-L==1) return L;
        long long lsz{0},rsz{0};
        for (auto p:parse)
            lsz+=p->l->sz,rsz+=p->r->sz;
        int mid{L+R>>1};
        if (lsz>l) {
            for (auto& p:parse)
                p=p->l;
            R=mid;
        }
        else if (rsz>l) {
            for (auto& p:parse)
                p=p->r;
            L=mid;
        }
        else return -1;
    }
}
const int N(5e5),V(1e6);
list<int> a[V+5];
pnode rt[V+5];
int main() {
    int n{read()},q{read()};
    int V{n+q};
    nil->l=nil->r=nil;
    for (int i{1};i<=n;++i) {
        rt[i]=nil;
        int l{read()};
        while (l--) {
            int x{read()};
            a[i].push_back(x);
            Insert(rt[i],x,1,V);
        }
    }
    while (q--) {
        int op{read()};
        if (op==1) {
            int x{read()},y{read()};
            a[x].push_back(y);
            Insert(rt[x],y,1,V);
        } else if (op==2) {
            int x{read()};
            Insert(rt[x],a[x].back(),-1,V);
            a[x].pop_back();
        } else if (op==3) {
            parse.clear();l=0;
            int L{read()};
            while (L--) {
                int x{read()};
                parse.push_back(rt[x]);
                l+=a[x].size();
            }
            l/=2;
            printf("%d\n",query(1,V+1));
        } else {
            int x1{read()},x2{read()},x3{read()};
            merge(rt[x1],rt[x2]);
            rt[x3]=rt[x1];
            a[x1].splice(a[x1].end(),a[x2]);
            swap(a[x1],a[x3]);
        }
    }
    return 0;
}
```
