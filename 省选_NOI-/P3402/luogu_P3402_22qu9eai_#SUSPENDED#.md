首先，我们来认识一个实用的 STL 容器 —— [**Rope**](https://doc.caiki.top/zh-cn/latest/%E7%AE%97%E6%B3%95%E4%B8%8E%E6%95%B0%E6%8D%AE%E7%BB%93%E6%9E%84/Rope.html)。

`Rope` 是一个基于可持久化线段树思想实现的 STL 容器。它定义于 `pbds` 扩展库，但相较于该库中其他一些定义较为复杂的组件（强烈吐槽 pbds 中的平衡树），`rope` 的使用方式十分简洁直观。且 `pbds` 扩展库在大部分 OI 赛事中均可使用。

其定义非常简单，例如声明一个存储 `int` 类型的 `rope`：

```cpp
rope<int> r;
```

其插入，删除，访问的时间复杂度都是 $O(\log(n))$ ，拷贝的时间复杂度是 $O(1)$。

除此之外，`rope` 的其他使用方式与 `string` 十分相似。

基于上述特性，我们很容易想到：在许多场景下，完全可以用 `rope` 来替代手写可持久化线段树和平衡树，从而大幅简化代码实现，下面就是其在可持久化并查集的实现。

经过测试，`Rope` 的效率比普通的可持久化更慢，约 $1.2 \sim 1.5$ 倍，但通过本题绰绰有余，但面对可持久化数组，平衡树加强版等题可能会被卡。

注意：由于现在需要可持久化，所以路径压缩这种均摊的方法肯定 TLE 飞，所以我们应该使用按秩合并来保证其正确的时间复杂度，及小的合并大的，证明可见 OI-wiki。



```
#include<bits/stdc++.h>
#include<bits/extc++.h>
using namespace std;
using namespace __gnu_cxx;
const int N=5e6;
struct node{
    int x,siz;    
};
rope<node>fa[N];

node find(int v,int x){
    node y=fa[v][x];
    if(y.x==x)return {x,y.siz};
    return find(v,y.x);
}
void merge(int v,int x,int y){
    node a=find(v,x);//x
    node b=find(v,y);//y
    if(a.siz>b.siz){
        //x<y -> x->y
        swap(a,b);
        swap(x,y);
    }
    fa[v].replace(b.x,{b.x,fa[v][b.x].siz+fa[v][a.x].siz});
    fa[v].replace(a.x,{b.x,0});
}
bool check(int v,int x,int y){
    return find(v,x).x==find(v,y).x;
}
int main(){
    // freopen("/home/liyifan202201/下载/P3402_2.in","r",stdin);
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    int n,m;
    cin>>n>>m;
    for(int i=0;i<=n;i++){
        fa[0].push_back({i,1});
    }
    for(int i=1;i<=m;i++){
        // cout<<i<<endl;
        int op,x,y;
        cin>>op>>x;
        if(op==1){
            cin>>y;
            fa[i]=fa[i-1];
            merge(i,x,y);
        }
        else if(op==2){
            fa[i]=fa[x];
        }
        else{
            fa[i]=fa[i-1];
            cin>>y;
            cout<<check(i,x,y)<<'\n';
        }
    }
}
```
