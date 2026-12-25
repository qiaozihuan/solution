思路是套路的，但是实现难度不小。

## 题意
给定二维平面上 $P$ 个点构成的正交闭合多边形栅栏。有 $N$ 头奶牛，每头奶牛从起点沿栅栏走到终点，且必定选择距离较短的方向。求每根栅栏柱子被奶牛触碰（经过或作为起终点）的次数。
## 思路
核心思路就是将复杂的二维平面几何移动，**转化为一维环形数组上的区间修改问题**。  
核心思想是**解耦维护的数据**，以降低编码难度。（比如分开维护点与点的关系与距离）
### 图论建模
栅栏的边均平行于坐标轴。  
我们将所有柱子分别按 $x$ 坐标和 $y$ 坐标进行分组，在组内排序后，**相邻的两个点即存在一条连边**（由于题目保证了柱子间有唯一合法连边，故无需特别判断）。  
- 按 $x$ 坐标分组后排序，相邻点连成的实际上是垂直边（$y$ 发生改变）。
- 按 $y$ 坐标分组后排序，相邻点连成的实际上是水平边（$x$ 发生改变）。

每个点的度数必定为 2，建图完成后，用一个简单的遍历即可提取出整个环。

### 化环成线
选取任意点作为起点（距离设为 $0$），顺着环遍历，计算每个柱子到起点的距离 $dist$，并求出栅栏总周长 $L$。

对于给定的奶牛二维坐标 $(x,y)$，利用二分找到其所在线段的端点，加上距离差值，即可将其映射为环上的一维坐标 $d$。

为了便于差分统计答案，我们不选择复制数组一次化环成线。
### 环上最短路与差分
设奶牛起终点的一维距离为 $d_1, d_2$，令 $X = \min(d_1, d_2), Y = \max(d_1, d_2)$，两点间的线段距离为 $dist = Y - X$。  
因为奶牛走最短路，我们比较 $dist$ 与 $L - dist$（即判断 $dist \times 2$ 与 $L$ 的关系）：
- 走内圈（不跨越首尾）：覆盖区间为 $[X, Y]$。
- 走外圈（跨越首尾）：覆盖区间被 $0$ 点切断，分为 $[Y, L)$ 和 $[0, X]$ 两段。利用二分定位这些距离对应的柱子下标区间，使用差分数组进行 $O(1)$ 的区间加法。

最后，对差分数组求一次前缀和，即可得到每个柱子的被触碰次数。

## 代码
```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N=2e5+5;
struct Point
{
    int x,y,id;
}pt[N];

vector<int>g[N];
ll dist[N];
int pos[N],cyc[N],diff[N];

int main()
{
    cin.tie(0)->sync_with_stdio(0);

    int n,p;cin>>n>>p;

    map<int,vector<pair<int,int> > >mx,my;
    for(int i=0;i<p;i++)
    {
        cin>>pt[i].x>>pt[i].y;
        pt[i].id=i;
        mx[pt[i].x].push_back({pt[i].y,i});
        my[pt[i].y].push_back({pt[i].x,i});
    }
    //图论建模
    for(auto &kv:mx)
    {
        auto &vec=kv.second;
        sort(vec.begin(),vec.end());
        for(int i=0;i<vec.size();i+=2)
        {
            int u=vec[i].second,v=vec[i+1].second;
            g[u].push_back(v);
            g[v].push_back(u);
        }
    }
    for(auto &kv:my)
    {
        auto &vec=kv.second;
        sort(vec.begin(),vec.end());
        for(int i=0;i<vec.size();i+=2)
        {
            int u=vec[i].second,v=vec[i+1].second;
            g[u].push_back(v);
            g[v].push_back(u);
        }
    }

    //化环成线
    int cur=0,pre=-1;
    ll curdist=0;
    for(int i=0;i<p;i++)
    {
        cyc[i]=cur;
        pos[cur]=i;
        dist[i]=curdist;
         
        int nxt=-1;
        for(int v:g[cur])
        {
            if(v!=pre){nxt=v;break;}
        }
        if(nxt==-1)nxt=g[cur][0];
        if(i<p-1)
        {
            curdist+=abs(pt[cur].x-pt[nxt].x)+abs(pt[cur].y-pt[nxt].y);
            pre=cur;
            cur=nxt;
        }
    }
    long long L = curdist + abs(pt[cur].x - pt[cyc[0]].x) + abs(pt[cur].y - pt[cyc[0]].y);


    auto get_d=[&](int x,int y)->long long //点坐标转换距离
    {
        if(mx.count(x))//竖边
        {
            auto &vec=mx[x];
            auto it=lower_bound(vec.begin(),vec.end(),make_pair(y,-1));
            if(it!=vec.end() and it->first==y)return dist[pos[it->second]];//恰好在柱子上的情况
            int idx=it-vec.begin();
            if(idx%2==1)
            {
                int u = vec[idx - 1].second, v = vec[idx].second;
                if ((pos[u] + 1) % p == pos[v]) return dist[pos[u]] + abs(y - pt[u].y);
                if ((pos[v] + 1) % p == pos[u]) return dist[pos[v]] + abs(y - pt[v].y);
            }
        }
        if (my.count(y)) //横边
        {
            auto& vec = my[y];
            auto it = lower_bound(vec.begin(), vec.end(), make_pair(x, -1));
            if (it != vec.end() and it->first == x) return dist[pos[it->second]];
            
            int idx = it - vec.begin();
            if (idx % 2 == 1) 
            {
                int u = vec[idx - 1].second, v = vec[idx].second;
                if ((pos[u] + 1) % p == pos[v]) return dist[pos[u]] + abs(x - pt[u].x);
                if ((pos[v] + 1) % p == pos[u]) return dist[pos[v]] + abs(x - pt[v].x);
            }
        }
        return 0;
    };
    //差分与答案统计
    for (int i = 0; i < n; i++) 
    {
        int x1, y1, x2, y2;
        cin >> x1 >> y1 >> x2 >> y2;
        ll d1 = get_d(x1, y1), d2 = get_d(x2, y2);
        
        ll mn = min(d1, d2), mx_d = max(d1, d2);
        ll d = mx_d - mn;
        
        if (d * 2 < L)
        { 
            int l = lower_bound(dist, dist + p, mn) - dist;
            int r = upper_bound(dist, dist + p, mx_d) - dist - 1;
            if (l <= r) diff[l]++, diff[r + 1]--;
        } 
        else 
        {            
            int l1 = lower_bound(dist, dist + p, mx_d) - dist;
            int r1 = p - 1;
            if (l1 <= r1) diff[l1]++, diff[r1 + 1]--;
            
            int l2 = 0;
            int r2 = upper_bound(dist, dist + p, mn) - dist - 1;
            if (l2 <= r2) diff[l2]++, diff[r2 + 1]--;
        }
    }

    vector<int> ans(p);
    int sum = 0;
    for (int i = 0; i < p; i++) 
    {
        sum += diff[i];
        ans[cyc[i]] = sum;
    }
    for (int i = 0; i < p; i++) cout << ans[i] << "\n";

    return 0;
}
```
