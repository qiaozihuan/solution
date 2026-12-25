### 题解
* 事实：在 DAG 上，$\forall i\in [2,n]$ 满足 $in_i>0$（其中 $in_i$ 表示 $i$ 这个点的入度）是从 $1$ 号点可以到达其他任意一个节点的充要条件。

所以，我们发现可以把所有边按公司编号离线下来，然后使用双指针就可以轻松算出以公司 $i$ 为右端点时满足能从 $1$ 号点到所有点的最大左端点，我们记为 $mx_i$。具体实现可以用线段树加减边，但我们发现其实只有单点修改全局查询，直接用 multiset 存一下每个点的入度即可。

然后我们就解决了询问中 $X=0$ 的情况。对于其他情况，我们考虑我们的查询区间其实就变成了 $[L-a,R+b]$ 且 $a+b=X$。

那么我们把二式带入，就变成了 $[L-X+b,R+b]$，那么有解的条件也就是 $mx_{R+b}\ge L-X+b$。

这时我们发现还是不太好判断，那么我们考虑把式子两边都减去一个 $R+b$。也就变成：$mx_{R+b}-(R+b)\ge L-R-X$。

这也是个比较经典的套路，把变量和下标一起考虑。那么我们用 st 表直接维护 $f_i=mx_i-i$，查询 $i\in [R,R+X]$ 中 $f_i$ 的最大值有没有满足上式的就行。
### AC_Code
代码比较简短，思路也比较清晰。
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 2e6 + 10;//开大点，有可能全不一样
int n, m, p, t, in[N], mx[N], f[N][22];
struct node{int a, b, c;};
vector<node>e, q;
vector<int> v;
multiset<int> s;
int find(int x){return lower_bound(v.begin(), v.end(), x) - v.begin() + 1;}
void add(node x){if(x.b == 1)return;s.erase(s.find(in[x.b])), s.insert(++ in[x.b]);}
void del(node x){if(x.b == 1)return;s.erase(s.find(in[x.b])), s.insert(-- in[x.b]);}
int get(int l, int r){int k = log2(r - l + 1);return max(f[l][k], f[r - (1 << k) + 1][k]);}
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0), cout.tie(0);
    cin >> n >> m >> p;
    for(int i = 1; i <= m; i ++){
        int a, b, c;
        cin >> a >> b >> c;
        v.push_back(c);
        e.push_back({a, b, c});
    }
    cin >> t;
    for(int i = 1; i <= t; i ++){
        int a, b, c;
        cin >> a >> b >> c;
        v.push_back(a), v.push_back(b), v.push_back(b + c);
        q.push_back({a, b, c});
    }
    sort(v.begin(), v.end());
    sort(e.begin(), e.end(), [](auto a, auto b){return a.c < b.c;});
    v.erase(unique(v.begin(), v.end()), v.end());
    for(int i = 0; i < m; i ++)e[i].c = find(e[i].c);
    for(int i = 2; i <= n; i ++)s.insert(in[i]);//别加 1 号点
    for(int i = 1, j = 0, k = 0; i <= v.size(); i ++){
        while(j < e.size() && e[j].c <= i)add(e[j ++]);//更新新边
        while(*s.begin() > 0 && k < e.size())mx[i] = e[k].c, del(e[k ++]);//找最大的左端点
        mx[i] = max(mx[i], mx[i - 1]);//显然要继承
        if(mx[i])f[i][0] = v[mx[i] - 1] - v[i - 1];//是用原来的差
        else f[i][0] = -2e9;//这里肯定是负值所以当不存在的时候要小一点
    }
    for(int j = 1; j < 22; j ++)for(int i = 1; i + (1 << j) - 1 <= v.size(); i ++)f[i][j] = max(f[i][j - 1], f[i + (1 << (j - 1))][j - 1]);//st表初始化
    for(int i = 0; i < t; i ++){
        if(q[i].c == 0){cout << ((mx[find(q[i].b)] >= find(q[i].a)) ? "Yes\n" : "No\n");}
        else cout << ((get(find(q[i].b), find(q[i].b + q[i].c)) >= q[i].a - q[i].b - q[i].c) ? "Yes\n" : "No\n");
    }//上面的式子
    return 0;
}
```
_完结撒花。_
