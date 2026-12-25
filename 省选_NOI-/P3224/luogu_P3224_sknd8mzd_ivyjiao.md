双倍经验：[AT_abc372_e [ABC372E] K-th Largest Connected Components](https://www.luogu.com.cn/problem/AT_abc372_e)。

介绍一种时间复杂度正确的 pb_ds 解法。

很明显这两种操作都能用平衡树 + 并查集维护。

但是手写 FHQ or Splay 太麻烦了，还不如打线段树合并呢，怎么办？

这时候就要用到我们亲爱的 pb_ds 中的 rb_tree_tag 了。

[rb_tree_tag 用法](https://oiwiki.org/lang/pb-ds/tree/)。

假设你已经学会了以上操作。

然后先建立一个并查集，并把每个节点 $i$ 加入到 $tr_i$ 里。

代码：

```cpp
for(int i=1;i<=n;i++){
    cin>>a[i];
    f[i]=i;
    tr[i].insert({a[i],i});
}
```

对于操作一（或初始加边），设 $fx=find(x),fy=find(y)$，则我们先把 $f_{fy}=fx$，然后依次把 $tr_y$ 中的所有节点加入到 $tr_x$ 中，并删除 $tr_y$ 中所有元素。

代码：

```cpp
int fx=find(f[x]),fy=find(f[y]);
if(fx==fy) continue;
f[fy]=fx;
while(tr[fy].size()){
    PII it=*tr[fy].find_by_order(0);
    tr[fx].insert(it);
    tr[fy].erase(tr[fy].upper_bound(it));
}
```

对于操作 $2$，设 $fx=find(x)$，若 $tr_x$ 中元素个数 $<y$，那么输出 $-1$，否则我们在 $tr_x$ 中找出排名为 $y$ 的数并输出其下标。

代码：

```cpp
int fx=find(f[x]);
if(tr[fx].size()<y) cout<<-1<<endl;
else cout<<(*tr[fx].find_by_order(y-1)).se<<endl;
```

细心的朋友可能在 oi-wiki 中发现了一个叫做 `join(x)` 的函数，实际上这玩意在实际应用中基本 P 用没有，直接忽略就行。

> `join(x)` 函数需要保证并入树的键的值域与被并入树的键的值域**不相交**（也就是说并入树内所有值必须全部大于 / 小于当前树内的所有值），否则会抛出 `join_error` 异常。
>
>如果要合并两棵值域有交集的树，需要将一棵树的元素一一插入到另一棵树中。
>
> ——oi-wiki

然后我们发现过不了，原因是暴力合并有可能会被卡到 $O(n^2)$，我们需要使用启发式合并进行优化，即每次把元素个数少的树合并到元素个数多的树中，这样时间复杂度是 $O(n)$ 的。

代码：

```cpp
int fx=find(f[x]),fy=find(f[y]);
if(fx==fy) continue;
if(tr[fx].size()<tr[fy].size()) f[fx]=fy,swap(fx,fy);
else f[fy]=fx;
while(tr[fy].size()){
    PII it=*tr[fy].find_by_order(0);
    tr[fx].insert(it);
    tr[fy].erase(tr[fy].upper_bound(it));
}
```

然后我们就过了。

代码：

```cpp
#include<bits/stdc++.h>
#include<bits/extc++.h>
#define PII pair<int,int>
#define fi first
#define se second
using namespace std;
using namespace __gnu_pbds;
const int N=1e5+1;
tree<PII,null_type,less_equal<PII>,rb_tree_tag,tree_order_statistics_node_update>tr[N];
int n,m,q,x,y,a[N],f[N];
char op;
int find(int x){
    if(f[x]==x) return x;
    return f[x]=find(f[x]);
}
int main(){
	cin>>n>>m;
    for(int i=1;i<=n;i++){
        cin>>a[i];
        f[i]=i;
        tr[i].insert({a[i],i});
    }
    while(m--){
        cin>>x>>y;
        int fx=find(x),fy=find(y);
        if(fx==fy) continue;
        if(tr[fx].size()<tr[fy].size()) f[fx]=fy,swap(fx,fy);
        else f[fy]=fx;
        while(tr[fy].size()){
            PII it=*tr[fy].find_by_order(0);
            tr[fx].insert(it);
            tr[fy].erase(tr[fy].upper_bound(it));
        }
    }
    cin>>q;
	while(q--){
        cin>>op>>x>>y;
        if(op=='Q'){
            int fx=find(f[x]);
            if(tr[fx].size()<y) cout<<-1<<endl;
            else cout<<(*tr[fx].find_by_order(y-1)).se<<endl;
        }
        else{
            int fx=find(f[x]),fy=find(f[y]);
            if(fx==fy) continue;
            if(tr[fx].size()<tr[fy].size()) f[fx]=fy,swap(fx,fy);
            else f[fy]=fx;
            while(tr[fy].size()){
                PII it=*tr[fy].find_by_order(0);
                tr[fx].insert(it);
                tr[fy].erase(tr[fy].upper_bound(it));
            }
        }
	}
}
```
