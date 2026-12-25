# 思路

首先看到题中定义的这个结构，容易发现这玩意类似边仙人掌，于是可以考虑构造圆方树。

观察 $k$ 三元图的圆方树的性质，则每一个方点一定代表一个三元环，连向环上的点，由于这个三元图是递归构建的，所以具有很强的类似对称的性质，初始时一定存在一个方点，方点的所有子节点子树大小相同，所以它是重心。以此类推，我们发现这个过程类似点分治，每次先选择原树的重心，在选取儿子节点为根的子树的重心，以此类推。

然后考虑如何着手去做判定，我们可以用一个简单的策略，如果是方点为重心，则一定有三个直接相连的节点，如果圆点为重心，则子树大小一定为 $1$。这样的话可以精确覆盖三元图的圆方树，不过要注意重心优先选方点而不是圆点。

注意如果有重边或子环，或者原图不联通，也是不行的。

时间复杂度 $O(n+m)$。

# 代码

```cpp
#include <bits/stdc++.h>
//#define int long long
using namespace std;

const int N = 4e5 + 5;
int n, m;
vector<int> g[N], tree[N];
map<pair<int,int>,bool> mmap;

int dfn[N], low[N], stk[N], top, dfncnt, tcnt;
bool vis[N], rect[N];

void tarjan(int u){
    dfn[u] = low[u] = ++dfncnt;
    stk[++top] = u;
    for(int v : g[u]){
        if(!dfn[v]){
            tarjan(v);
            low[u] = min(low[u], low[v]);
            if(low[v]>=dfn[u]){
                rect[++tcnt] = 1;
                while(top && stk[top] != v){
                    // cerr << stk[top] << " " << tcnt << endl;
                    tree[stk[top]].push_back(tcnt);
                    tree[tcnt].push_back(stk[top--]);
                }
                // cerr << stk[top] << " " << tcnt << endl;
                tree[stk[top]].push_back(tcnt);
                tree[tcnt].push_back(stk[top--]);
                // cerr << u << ' '<< tcnt << endl;
                tree[u].push_back(tcnt);
                tree[tcnt].push_back(u);
            }
        }
        else low[u] = min(low[u], dfn[v]);
    }
}

int siz[N], mxsiz[N], nowsiz, nowcenter;

void findroot(int u, int fa){
	siz[u] = 1; mxsiz[u] = 0;
	for(int v : tree[u]){
		if(v == fa || vis[v]) continue;
		findroot(v, u);
		mxsiz[u] = max(mxsiz[u], siz[v]);
		siz[u] += siz[v];
	}
	mxsiz[u] = max(mxsiz[u], nowsiz - siz[u]);
    if(mxsiz[u] == mxsiz[nowcenter]){
        if(rect[u]) nowcenter = u;
    }
	else if(mxsiz[u] < mxsiz[nowcenter]) nowcenter = u;
}


void solve(int u){
    vis[u] = 1;
    if(!rect[u] && siz[u] != 1){
        // cerr << "fault because " << u << " is not a rect but have an illegal size " << siz[u] << ' ' << mxsiz[u] << '\n';
        cout << "ne\n";
        exit(0);
    }
    if(rect[u] && tree[u].size() != 3){
        // cerr << "fault because " << u << " is a rect but have an illegal degree " << tree[u].size() << '\n';
        cout << "ne\n";
        exit(0);
    }
    for(int v : tree[u]){
        if(vis[v]) continue;
		nowsiz = siz[v];
		mxsiz[nowcenter = 0] = INT_MAX;
        findroot(v, 0);
        findroot(nowcenter, 0);
        solve(nowcenter);
    }
}

signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0);cout.tie(0);
    cin >> n >> m;
    for(int i=1;i<=m;i++){
        int x, y;
        cin >> x >> y;
        g[x].push_back(y);
        g[y].push_back(x);
        if(mmap[{x, y}] || x == y){
            cout << "ne\n";
            return 0;
        }
        mmap[{x, y}] = mmap[{y, x}] = 1;
    }
    tcnt = n;
    tarjan(1);
    for(int i=1;i<=n;i++){
        if(!dfn[i]){
            cout << "ne\n";
            return 0;
        }
    }
    nowsiz = mxsiz[0] = tcnt;
	findroot(1, 0);
    findroot(nowcenter, 0);
	solve(nowcenter);
    cout << "da\n";
    return 0;
}

// Written by xiezheyuan
```
