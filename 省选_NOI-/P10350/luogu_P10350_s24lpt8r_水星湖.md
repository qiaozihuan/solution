很妙的题。

如果没有操作二，是比较容易的。将每一个 $(a_i,b_i)$ 看成一条边。如果当前询问连接的两个点有一个已经确定了，或者两个点在同个连通块内，那么这个连通块的点就都有电脑了。可以用并查集维护。

发现操作二就是把一个点从集合里面单独拿出来，如果暴力做这个复杂度是错的。但是我们可以直接给这个集合大小减一，并且建一个新点作为拿出来的这个点即可。删掉的点留在之前的集合也不会有影响。实现的时候给每个 $i$ 存一个 $id_i$ 表示编号为 $i$ 的居民此时对应的点的编号是 $id_i$ 就行了。

::::info[code]

```cpp
#include<bits/stdc++.h>
using namespace std;

namespace z {
const int N = 1.3e6 + 5, mod = 998244353;
#define int long long
int n, q;
int fa[N], ans[N], sz[N], id[N];
int find(int x) {
    return fa[x] == x ? x : fa[x] = find(fa[x]);
}
void main() {
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
	cin >> n >> q;
    for(int i = 1; i <= n + q; i++) id[i] = fa[i] = i, sz[i] = 1;
    while(q--) {
        string op; cin >> op;
        if(op[0] == '+') {
            int x, y; cin >> x >> y;
            x = find(id[x]), y = find(id[y]);
            if(x == y) {
                ans[x] = 1;
                continue;
            }
            fa[x] = y;
            ans[y] |= ans[x];
            sz[y] += sz[x];
        }
        if(op[0] == '-') {
            int x; cin >> x;
            int fx = find(id[x]);
            id[x] = ++n;
            x = fx;
            sz[x]--;
        }
        if(op[0] == '?') {
            int x; cin >> x;
            x = find(id[x]);
            if(sz[x] > 1 && !ans[x]) cout << '?';
            if(sz[x] > 1 && ans[x])  cout << 1;
            if(sz[x] == 1) cout << ans[x]; 
        }
    }
    
}

#undef int

}

int main() {
	z::main();
	return 0;
}



```

::::
