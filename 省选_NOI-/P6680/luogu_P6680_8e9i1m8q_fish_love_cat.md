你是一只刚学完启发式合并的风铃草。

你刚刚拼尽全力战胜了 P8907，于是决定再开一题练练手。

诶[……？](https://www.luogu.com.cn/discuss/1250765)

---

显然可以给边定向，从编号小的连向编号大的。

思考暴力怎么写。

我们需要按照拓扑序确定 $a$ 进行加边，这样才不会出现原先操作过的点之后还需要进行操作。

但是每次连边的时候都给所有出边连一个完全图显然不是什么优秀的做法。

考虑优化。

注意到我们可以只把编号最小的那个点和所有点建边，因为之后肯定会优先解决这个点，在解决这个点的时候这些边也会被连上。

于是我们只需要把当前操作的点和编号最小的这个点的边集进行合并即可。

启发式合并可以做到 $O(n\log^2 n)$。

边集使用 `set` 去重，增加的边的数量可以通过大小的变化来计算。

```cpp
#include<bits/stdc++.h>
using namespace std;
set<int>st[200005];
int lf[200005];
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    int n,m;
    cin>>n>>m;
    long long ans=m;
    for(int i=1;i<=n;i++)
    lf[i]=i;
    while(m--){
        int u,v;
        cin>>u>>v;
        if(u>v)swap(u,v);
        st[u].insert(v);
    }
    for(int i=1;i<=n;i++){
        if(st[lf[i]].empty())continue;
        int x=*st[lf[i]].begin();
        int qwq=st[lf[x]].size();
        if(qwq>st[lf[i]].size())
        st[lf[x]].insert(st[lf[i]].begin(),st[lf[i]].end()),st[lf[x]].erase(x),st[lf[i]].clear();
        else st[lf[i]].insert(st[lf[x]].begin(),st[lf[x]].end()),st[lf[x]].clear(),lf[x]=lf[i],st[lf[x]].erase(x);
        ans+=st[lf[x]].size()-qwq;
    }
    cout<<ans;
    return 0;
}
// 她至始至终对妹妹露出开心的笑脸。

//「…………」
// 那一幕使我再也无法忍受。

//「——爱丽洁。」
```
