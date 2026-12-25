Zero 带小萌新学习博弈论[第二弹](https://www.luogu.com.cn/article/bba74ltk)喵喵。

本期笑点：注意力太差，Zero 念了好几遍做法结果因为最糖的地方不会构造所以没听懂。因为所以没有小剧场。

---

这是一个 DAG，一定会走到叶子的部分。

注意到 $y<x$，所以一定会变化叶子。

**出发点可以直接是叶子，于是叶子可以直接变小若干个。**~~我怎么这么笨蛋的地方没想到。~~

前面的点修改对叶子产生变化，若变大对手显然可以操作一步使叶子变回原大小，若变小那等价于直接在叶子上处理。

于是以前面作为起始不会影响到以叶子作为起始时的局面，也就是说把前面的扔掉不会影响胜负。

嘟嘟，那也就是独立的若干个叶子可以选择变小若干个，于是就是【模板】Nim 游戏了。

```cpp
#include<bits/stdc++.h>
using namespace std;
int a[505][505];
int main(){
    int n,m;
    cin>>n>>m;
    for(int i=1;i<=n;i++)
    a[i][m+1]=-1;
    for(int i=1;i<=m;i++)
    a[n+1][i]=-1;
    for(int i=1;i<=n;i++)
    for(int j=1;j<=m;j++)
    cin>>a[i][j];
    int ans=0;
    for(int i=1;i<=n;i++)
    for(int j=1;j<=m;j++)
    if(a[i+1][j]==-1&&a[i][j+1]==-1&&a[i][j]!=-1)
    ans^=a[i][j];
    if(!ans)puts("second");
    else puts("first");
    return 0;
}
//「如果你也会那个的话，我可以跟你一起旅行喔？」
//「啊，这样有点麻烦。」
//「イレイナ小姐真是该死的老实呢。」
```
