细节较多的一道题。

### 思路

考虑图论建模，把车看做节点，车位就是栈。我们给相同颜色的节点以及存在于同一栈内节点连边。

我们称栈中唯一元素的节点为自由点，那么两个节点可以配对，其要么都是自由点，要么一个是自由点一个是栈顶元素。

首先显然的一点，如果颜色 $i$ 的两个节点中有一个节点为自由点，且另一个节点可以与其配对，直接与其匹配肯定不劣。如果这两个都是自由点，就会产生一个空位；反之，一个自由点一个栈顶的话，就会产生一个新的自由点。

故上述操作可以连续产生，形成一个链状结构，而且该操作不会占用空位，甚至可以产生空位。因此我们理应优先处理完这种情况，称这种链状结构为好链。

考虑什么时候自由点不能直接配对，就是与其同色的元素是栈底元素的时候。那么我们希望把其所在的栈顶元素挪开，使其与对应的同色节点配对。由于先前我们已经处理完了所有可直接配对的自由点，**包括配对时产生的新自由点**。

因此，不能直接配对的自由点所在的一定是一条长度至少为 $6$ 的链，且其链首与链尾也必定为自由点。该链中至少存在一种颜色，其两个节点都是栈顶元素。我们称这种链为坏链。

我们从左往右依次处理这样的节点，把这两个节点丢到一个空位中配对，若没有空位则无解。随后就会产生两个新的自由点，左边的与原链首形成了一条新的链，不难发现这条链是一个好链，而右边的新自由点则作为新的链首与原链尾形成一条新的链，若其为好链，直接处理；若其为坏链，重复上述操作。

一条好链可能接在一条坏链的前面或者后面，我们处理完所有的好链就可以找出所有的坏链。当一条独立的好链被处理掉时会产生一个新的空位。

因此，我们不难发现，在处理一个坏链时，会消耗一个空位，同时，产生一个独立的好链，进而得到一个新的空位，故处理坏链时占用的空位是临时的，且至多占用一个。

我们处理完所有的链状结构后就只有环了。

我们照搬对链的好坏判定到环上，一个环是好的当且仅当其内部的元素不存在一种颜色，其两个节点都是栈顶元素。

对于一个好环，我们把一个栈顶元素挪到空位上，它就变成了一个好链了，可以直接处理并且产生一个新的空位，因此占用的空位也是临时的。

对于一个坏环，我们把两个颜色相同的栈顶元素挪到空位里后，就会可能产生一条坏链，而且其前后可能拼了两条好链，故处理掉好链后按照处理坏链的方法把坏链处理掉即可。当环内恰好只有一种颜色的两个节点为栈顶元素，删除其后就为一条好链，直接处理就行。

环直接相互独立，故处理好环和坏环的顺序没有严格要求，但处理坏链前需要处理完所有的好链。

按照上述策略模拟即可。

:::success[参考代码]
```cpp
#include<bits/stdc++.h>
#define cin_fast ios::sync_with_stdio(false) , cin.tie(0) , cout.tie(0)
//#define int long long
#define in(a) a = read()
#define PII pair<int , int>
using namespace std;
typedef long long ll;
const int N = 4e5 + 5 , mod = 998244353 , inf = 0x3f3f3f3f;
const long long INF = 0x3f3f3f3f3f3f3f3f;
inline int read() {
    int x = 0 , ch = getchar() , f = 0;
    while('9' < ch || ch < '0') f |= ch == '-' , ch = getchar();
    while('0' <= ch && ch <= '9') x = (x << 3) + (x << 1) + ch - '0' , ch = getchar();
    return f ? -x : x;
}
#define ps(x) (x > m ? x - m : x)
int n , m , a[N] , b[N] , id[N] , id2[N] , to[N];
bool vis[N];
vector<PII>ans; // 记录答案
vector<int>K; // 记录空位
queue<int>q; // 记录坏链起点
void solve(int i) { // 处理好链
    if(vis[i] || b[i] != 3) return; // 只从未处理的自由点开始
    if(b[to[i]] != 2) {
        int u = i;
        while(1) {
            int v = to[u];
            vis[u] = vis[v] = 1;
            ans.emplace_back(ps(v) , ps(u));
            if(b[v] == 3) { // 处理完好链，产生一个空位
                K.emplace_back(ps(v));
                break;
            } else if(b[v] == 1) {
                u = v + m;
                if(b[to[u]] == 2) { // 到达一个坏链的起点
                    b[u] = 3 , q.push(u);
                    break;
                }
            }
        }
    } else q.push(i); // 这个链不是好链，是坏链的起点
}
void solve2() { // 处理坏链
    while(!q.empty()){
        int u = q.front();
        q.pop();
        if(vis[u]) continue;
        while(1) { // 找两个颜色相同的栈顶元素
            int v = to[u];
            if(b[u] == 1 && b[v] == 1) break;
            if(v > m) u = v - m;
            else u = v + m;
        }
        vis[u] = vis[to[u]] = 1;
        if(K.empty()) { // 没空位了则无解
            cout << "-1";
            exit(0);
        }
        int p = K.back();
        K.pop_back();
        ans.emplace_back(ps(u) , p);
        ans.emplace_back(ps(to[u]) , p);
        vis[u] = vis[to[u]] = 1;
        b[u + m] = b[to[u] + m] = 3;
        solve(u + m) , solve(to[u] + m); // 处理可能新产生的好链
    }
}
signed main() {
    //cin_fast;
    in(n) , in(m);
    for(int i = 1 ; i <= m ; i ++) {
        in(a[i + m]) , in(a[i]);
        if(a[i]) {
            if(id[a[i]]) id2[a[i]] = i;
            else id[a[i]] = i;
        }
        if(a[i + m]) {
            if(id[a[i + m]]) id2[a[i + m]] = i + m;
            else id[a[i + m]] = i + m;
        }
        if(a[i] == 0 && a[i + m] != 0) b[i + m] = 3; // 区分自由点、栈顶、栈底元素
        if(a[i] != 0 && a[i + m] == 0) b[i] = 3;
        if(a[i] != 0 && a[i + m] != 0) b[i] = 1 , b[i + m] = 2;
        if(a[i] == 0 && a[i + m] == 0) K.emplace_back(i);
    }
    for(int i = 1 ; i <= n ; i ++) { // 建图
        to[id[i]] = id2[i];
        to[id2[i]] = id[i];
        if(id[i] + m == id2[i]) {
            vis[id[i]] = vis[id2[i]] = 1;
        }
    }
    for(int i = 1 ; i <= m + m ; i ++) solve(i); // 处理所有好链
    solve2(); // 处理所有坏链
    for(int i = 1 ; i <= m ; i ++) { // 处理所有坏环
        if(a[i] != 0 && b[i] == 1 && b[to[i]] == 1 && !vis[i]) {
            if(K.empty()) {
                cout << "-1";
                return 0;
            }
            int p = K.back();
            K.pop_back();
            ans.emplace_back(ps(i) , p);
            ans.emplace_back(ps(to[i]) , p);
            vis[i] = vis[to[i]] = 1;
            b[i + m] = b[to[i] + m] = 3;
            solve(i + m) , solve(to[i] + m);
            solve2();
        }
    }
    for(int i = 1 ; i <= m ; i ++) { // 处理所有好环
        if(a[i] != 0 && !vis[i]) {
            if(K.empty()) {
                cout << "-1";
                return 0;
            }
            int p = K.back();
            K.pop_back();
            ans.emplace_back(ps(i) , p);
            vis[i] = vis[to[i]] = 1;
            int u = i + m;
            while(u != to[i]) {
                int v = to[u];
                vis[u] = vis[v] = 1;
                ans.emplace_back(ps(v) , ps(u));
                u = v + m;
            }
            ans.emplace_back(ps(to[i]) , p);
            K.emplace_back(ps(to[i]));
        }
    }
    cout << ans.size() << '\n';
    for(auto [x , y] : ans) cout << x << ' ' << y << '\n';
    return 0;
}
```
:::
