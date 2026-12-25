### 题意
说的很明白了，弱联通有向图最小环。
### 分析
由于 $-1 \le m - n \le 1500$，所以考虑广义串并联方法。

但这是有向图，于是发明。

1.缩一度点：把没出度或没入度全删了，因为无法构成环。

2.串联：边 $(u, c)$ 和 $(c, v)$ 缩为 $(u, v)$，边权相加。

3.并联：有重边取其中边权较小的。

缩完后图自然满足 $n \le 2 \times 1500, m \le 3 \times 1500$。

具体剩余点数和边数分析和广义串并联方法的分析类似，采用度数和点数关系列不等式，其他题解讲的很清楚了。

剩余的就是 $O(nm\log m)$ 的 Dijkstra 找最小环，然后就结束了。

避雷几个坑，重边的处理挺恶心的；缩一度点时可能会给原本弱联通的图整成不连通，然后就有些小细节要处理；与无向图不同，有向图要同时维护边集和反边集，然后又有些小细节。

```cpp
map <int, int> edge[N], redge[N];
int ans = inf;
bool add(int a, int b, int x){
  if (a == b){
    chkmn(ans, x);
    return false;
  }
  bool flag = 1;
  if (edge[a].find(b) != edge[a].end()){
    auto w = edge[a][b];
    x = min(x, w);
    flag = 0;
  }
  redge[b][a] = edge[a][b] = x;
  return flag;
}
void del(int u, int v){
  assert(edge[u].find(v) != edge[u].end()), assert(redge[v].find(u) != redge[v].end());
  edge[u].erase(edge[u].find(v)), redge[v].erase(redge[v].find(u));
}
```

这里给出我的维护边集代码，同时解决了自环和重边。

有自环直接给答案 $\operatorname{checkmin}$ 一下，然后无视自环。

有重边直接在加边时合并，这样方便一些。
