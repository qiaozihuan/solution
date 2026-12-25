## 前言

神秘。

## Solution

这个询问的形式非常奇怪啊。

看上去，只能考虑随机化一类的东西。

首先随机一个点 $u$，遍历当前连通块，找到距离 $u$ 最近的点 $v$。

不难发现 $u$ 和 $v$ 之间是存在一条边的。

我们把这条边断开，再次检查连通块里的所有点是距哪一侧更近，然后将两侧的点递归下去处理。

这个东西看上去期望是 $T(n) = 2n-3 + 2T(\frac{n}{2})$ 的，实际写一下你会发现根本过不去。

---

这是为什么？不难发现如果只是随机其中的一个点，并找出其中的某一条边，则这个点可能随机得非常偏，以至于选出来的 $v$ 恰好是叶子节点。

这种情况下，我们的复杂度会退化地非常严重，我们需要一个更稳定的做法。

---

考虑同时随机两个点 $u$ 和 $v$，我们不直接找边，而是检查连通块里的每个点更靠近哪一侧。

不难发现我们会得到将树分割成两块的方案，此时中间的那条边连接的是距离 $v$ 最近的 $u$ 块中的点和距离 $u$ 最近的 $v$ 块中的点。

对这两个块遍历一遍，找出来中间的边，往下递归即可。

---

期望是 $T(n) = 2n-4 + 2T(\frac{n}{2})$ 的，但是怎么还是过不去。

注意到寻找两块之间的边的过程有点太浪费询问次数了，观察到递归返回时再处理块间的边也是可以的，所以我们考虑在一棵已知的树上询问。

考虑 dfs 优化这个过程。

具体地，从 $u$ 出发，检查当前节点所有子节点，找距 $v$ 更近的那个子树，然后走进去。

不难发现，最后走到叶子节点的时候，就找到了连边的一个端点。

当然，更好的选择是直接点分治 / 树上二分状物，不过加上 dfs 优化以后其实就能跑过去了，这两个优化并没有太大意义。

## Code

:::success[代码]
```cpp
#include<bits/stdc++.h>
#define inf 0x3f3f3f3f
#define infll 0x3f3f3f3f3f3f3f3fll
#define uint unsigned int
#define ulong unsigned long
using namespace std;

mt19937 mtg((unsigned int)chrono::high_resolution_clock().now().time_since_epoch().count());
int f(int l,int r){return mtg()%(r-l+1)+l;}

bool query(int a,int b,int c){ // a < b ? 1 : 0
    cout<<"? "<<a<<" "<<b<<" "<<c<<endl;
    char x;cin>>x;
    return x=='A';
}

// bool query(int a,int b,int c){ // a <= b ? 1 : 0
//     cout<<"? "<<c<<" "<<a<<" "<<b<<endl;
//     char x;cin>>x;
//     return x=='0'||x=='1';
// }

set<pair<int,int> > st;
vector<int> g[1010];

int find(int root,int x){
    while(true){
        int nxt=root;
        for(int y:g[root]) if(query(y,nxt,x)) nxt=y;
        if(nxt==root) return root;
        root=nxt;
    }
}

void solve(vector<int> a){
    int n=(int)a.size();
    if(n==1) return;

    shuffle(a.begin(),a.end(),mtg);int u=a.back();a.pop_back();
    shuffle(a.begin(),a.end(),mtg);int v=a.back();a.pop_back();

    vector<int> us(1,u),vs(1,v);
    for(int y:a){
        if(query(u,v,y)) us.push_back(y);
        else vs.push_back(y);
    }

    solve(us),solve(vs);

    int vh=find(u,v);
    int uh=find(v,u);

    st.insert({vh,uh});
    g[vh].push_back(uh),g[uh].push_back(vh);
}

int main(){
    cin.tie(0)->sync_with_stdio(false);
    
    int n;cin>>n;

    vector<int> a;
    for(int i=1;i<=n;i++) a.push_back(i);

    solve(a);

    cout<<"!\n";
    for(auto [x,y]:st) cout<<x<<" "<<y<<"\n";
    cout.flush();
    
    # ifdef KarmaticEnding
    cerr<<"\n\033[1;38;2;234;200;225mUsed time: "<<clock()*1.0/CLOCKS_PER_SEC<<"s.\033[0m\n";
    # endif
    return 0;
}
```
:::
