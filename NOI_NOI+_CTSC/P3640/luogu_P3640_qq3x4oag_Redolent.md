这题考察对各种最短路算法的理解和观察代码的能力。

### Sbutask1 & Subtask3

要求卡 Floyd。无论图的形态如何，Floyd 算法的时间复杂度都是 $\mathcal{O}(V^3)$。所以直接输出一个 $101$ 个点 $0$ 条边的图即可。询问 $1$ 次任意两个点间的最短路。

#### 参考实现

```cpp
#include <bits/stdc++.h>
using namespace std;
signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0),cout.tie(0);
    int n=101;
    cout<<n<<'\n';
    for(int i=0;i<n;i++)cout<<"0\n";
    int q=1;cout<<q<<'\n';
    while(q--)cout<<0<<' '<<n-1<<'\n';
    return 0;
}
```

### Subtask2 & Subtask5

要求卡 BellmanFord。众所周知 BellmanFord 的时间复杂度最大是 $\mathcal{O}(QVE)$ 的，要卡也很容易，构造一个最短路经过 $n$ 个点的图即可。于是可以从 $i$ 向 $i-1$ 连边，边权为任意非负整数，形成一条链，然后剩下的边沿链的反方向（从小到大）连就可以了。询问 $10$ 次 $V-1$ 到 $0$ 的最短路。

这里要注意构造链时不能从 $i$ 向 $i+1$ 连边然后询问 $0$ 到 $V-1$，这样和代码的遍历顺序一样，一次就能找到最短路。

#### Subtask2 参考实现

```cpp
#include <bits/stdc++.h>
using namespace std;
signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0),cout.tie(0);
    int n=100;cout<<n<<'\n';
    vector<vector<pair<int,int>>>edge(n);
    for(int i=1;i<n;i++)edge[i].push_back(make_pair(0,i-1));
    for(int i=0;i<50;i++)for(int j=1;j<=19;j++)edge[i].push_back(make_pair(1e5,i+j));
    for(int i=0;i<n;i++){
        cout<<edge[i].size()<<' ';
        for(pair<int,int>x:edge[i])cout<<x.second<<' '<<x.first<<' ';
        cout<<'\n';
    }
    int q=10;cout<<q<<'\n';
    while(q--)cout<<n-1<<' '<<0<<'\n';
    return 0;
}
```

#### Subtask5 参考实现

```cpp
#include <bits/stdc++.h>
using namespace std;
signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0),cout.tie(0);
    int n=300;cout<<n<<'\n';
    vector<vector<pair<int,int>>>edge(n);
    for(int i=1;i<n;i++)edge[i].push_back(make_pair(0,i-1));
    for(int i=1;i<=48;i++)edge[0].push_back(make_pair(1e5,i));
    for(int i=0;i<n;i++){
        cout<<edge[i].size()<<' ';
        for(pair<int,int>x:edge[i])cout<<x.second<<' '<<x.first<<' ';
        cout<<'\n';
    }
    int q=10;cout<<q<<'\n';
    while(q--)cout<<n-1<<' '<<0<<'\n';
    return 0;
}
```

### Subtask3 & Subtask 6

要求卡 Dijkstra。首先注意到边权可能为负。题目给出的 Dijkstra 算法的实现与我们平时用的版本可能略有不同。题目中给出的实现实际上在负权图上通过一个点可能出堆被更新多次，来保证答案的正确性。但是这样时间复杂度就得不到保证了。

我们要卡掉 Dijkstra，就要让一个点多次出堆去更新其他点。于是我们构造一种如下图的结构：

![](https://cdn.luogu.com.cn/upload/image_hosting/efl9rt3x.png)

手动模拟一下就能发现，节点 $2$ 和 $4$ 在第一次到达时并不是最优的。每个形如这样的结构都会使后面的节点重复被更新，于是多重复几次这样的结构就可以把时间复杂度卡到 $\mathcal{O}(2^V)$。

#### 参考实现

```cpp
#include <bits/stdc++.h>
using namespace std;
signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0),cout.tie(0);
    int n=33;cout<<n<<'\n';
    vector<vector<pair<int,int>>>edge(n);
    for(int i=0,len=1e6-1;i+2<n;i+=2,len>>=1){
        edge[i].push_back(make_pair(-1,i+1));
        edge[i+1].push_back(make_pair(-len,i+2));
        edge[i].push_back(make_pair(-2,i+2));
    }
    for(int i=0;i<n;i++){
        cout<<edge[i].size()<<' ';
        for(pair<int,int>x:edge[i])cout<<x.second<<' '<<x.first<<' ';
        cout<<'\n';
    }
    int q=6;cout<<q<<'\n';
    while(q--)cout<<0<<' '<<n-1<<'\n';
    return 0;
}
```

### Subtask7 & Subtask 8

最后两个点就不是最短路了。`Gamble1` 是一定通过，`Gamble2` 是一定会 T。也就是说我们要一次把给出的代码卡掉，一次要放过去。题目给出的 $T=3004$，而 $E>1500$，说明要拿满分 $E=1501$。

首先给出的代码是类似搜索的东西，于是在题目给的数据范围下随机一张图足以卡掉。

#### Subtask7 参考实现

```cpp
#include <bits/stdc++.h>
using namespace std;
mt19937 f(chrono::steady_clock::now().time_since_epoch().count());
int rd(int l,int r){return f()%(r-l+1)+l;}
map<pair<int,int>,bool>mp;
signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0),cout.tie(0);
    int n=71,m=1501;
    cout<<n<<' '<<m<<'\n';
    for(int i=1;i<=m;i++){
        int x=rd(0,n-1),y=rd(0,n-1);
        while(mp[{x,y}]||x==y)x=rd(0,n-1),y=rd(0,n-1);
        cout<<x<<' '<<y<<'\n';
        mp[{x,y}]=mp[{y,x}]=1;
    }
    return 0;
}
```

然后考虑放过去。设答案为 $K$，则该代码的时间复杂度为 $\mathcal{O}(KE+K^2V))$，所以我们要让答案尽量小。我们考虑求出最小可能答案。首先 $K=1$ 显然无解。考虑 $K=2$ 的情况，我们钦定奇数点标号为 $1$，偶数点标号为 $2$，那么可以从所有奇数点向所有偶数点分别连边，最多连 $499\times500=249500$ 条边，于是连其中 $1501$ 条即可。

#### Subtask8 参考实现

```cpp
#include <bits/stdc++.h>
using namespace std;
signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0),cout.tie(0);
    int n=999,m=1501;
    cout<<n<<' '<<m<<'\n';
    for(int i=0;i<n;i+=2){
        for(int j=i+1;j<n;j+=2){
            cout<<i<<' '<<j<<'\n';
            m--;
            if(!m)break;
        }
        if(!m)break;
    }
    return 0;
}
```
