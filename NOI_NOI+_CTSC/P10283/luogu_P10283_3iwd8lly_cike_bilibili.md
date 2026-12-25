wc 了我怎么连上 01-trie 都没想到，鉴定为题做少了。

上 01-trie，考虑合法状态，就是任何一个终止点的祖先链上没有终止节点，考虑将原 trie 树调整至合法状态。

考虑从下往上调整，记录 $f_i$ 表示假设在 $i$ 节点插入了一个字符串，调整至合法的最少步数，如果是叶子节点，$f_i=2$，因为叶子上本身就有一个终止节点，只能将其分至两侧；如果只有一边是空的，则 $f_i=1$，即调整至空儿子中；否则 $f_i=\min \{f_{ls},f_{rs}\} +1$，即选一边传下去。

从下往上调整时，我们如果遇到了终止点，就挑一边 $f$ 值小的位置递归下去，然后重构路径上的 $f$ 值即可，容易证明这样做一定永远处于最优状态。

复杂度 $O(n \log n + \sum |s_i|)$。

由于我太菜了所以贴个代码。

```cpp
#include <bits/stdc++.h>
#define ls tree[i].ch[0]
#define rs tree[i].ch[1]
#define ll long long
#define ull unsigned long long
using namespace std;
inline int read(){
    int ans=0,w=1;
    char ch=getchar();
    while(ch<48||ch>57){
        if(ch=='-')w=-1;
        ch=getchar();
    }
    while(ch>=48&&ch<=57){
        ans=(ans<<1)+(ans<<3)+ch-48;
        ch=getchar();
    }
    return w*ans;
}
int n;
struct tree{
    int ch[2];
    int cnt;
    int val;
}tree[3000005];
int tim=1;
void pushup(int i){
    if(!ls&&!rs)tree[i].val=2;
    else if(!ls||!rs)tree[i].val=1;
    else tree[i].val=min(tree[ls].val,tree[rs].val)+1;
}
void insert(string s){
    int len=s.size();
    int u=1;
    for(int i=0;i<len;i++){
        if(!tree[u].ch[s[i]-'0'])tree[u].ch[s[i]-'0']=++tim;
        u=tree[u].ch[s[i]-'0'];
    }
    // cerr<<u<<'\n';
    tree[u].cnt++;
}
void dp(int x){
    for(int i:{0,1})if(tree[x].ch[i])dp(tree[x].ch[i]);
    pushup(x);
}
void put(int i){
    if(!ls&&!rs){
        ls=++tim,rs=++tim;
        tree[ls].val=tree[rs].val=2;
        pushup(i);
        return;
    }
    if(!ls){
        ls=++tim;
        tree[ls].val=2;
        pushup(i);
        return;
    }
    if(!rs){
        rs=++tim;
        tree[rs].val=2;
        pushup(i);
        return;
    }
    if(tree[ls].val<=tree[rs].val){
        put(ls);
        pushup(i);
    }else{
        put(rs);
        pushup(i);
    }
}
ll ans=0;
void work(int x){
    // cerr<<x<<' '<<tree[x].ch[0]<<' '<<tree[x].ch[1]<<' '<<tree[x].cnt<<"\n";
    for(int i:{0,1})if(tree[x].ch[i])work(tree[x].ch[i]);
    if(!tree[x].ch[0]&&!tree[x].ch[1])--tree[x].cnt;
    else pushup(x);
    while(tree[x].cnt--){
        ans+=tree[x].val;
        put(x);
    }
}
signed main(){
    n=read();
    for(int i=1;i<=n;i++){
        string s;
        cin>>s;
        insert(s);
    }
    dp(1);
    work(1);
    cout<<ans<<"\n";
    return 0;
}
```
