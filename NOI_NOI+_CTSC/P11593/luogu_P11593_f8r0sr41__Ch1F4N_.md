纯抽象题。

整个过程非常诡异，貌似直接对着走的路径刻画完全没法做。

注意到你走过的路径可以不拿金币，并且你能不能走过只与金币数有关，而金币数只会因为你拿金币的位置而变化。

考虑直接刻画拿了金币的位置按顺序构成的序列 $l_1,l_2,\dots,l_k$，需要满足 $l_i,l_{i+1}$ 之间存在全部满足 $d<=i+1$ 的路径。

你发现一个很难办的事情是你希望路径尽可能长但是路径长了反而会阻碍你继续走，两个方向上的最优化目标不一致，考虑将这个过程倒过来，二分答案 $mid$，你希望找一个序列 $l_1,l_2,\dots,l_{mid}$ 满足 $l_i,l_{i+1}$ 之间存在全部满足 $d<=mid-i$ 的路径，此时你的两个方向的最优化目标都是使你目前拥有的金币尽可能地少。

不过还是不太能做，考虑既然限制和 $d$ 与联通性相关，于是我们考虑按照 $d$ 从大往小加入所有位置，对于每个连通块维护最开始从某一个边缘位置出发走到连通块内某一个点最少可以有多少金币，我们猜测我们并不关心这个点具体在哪，只关心其所在的连通块，也就是这个点可以抵达连通块内所有点，原因可以推导到后面再去寻找。考虑加入 $d=i$ 的位置时，所有最少金币大于 $i$ 的连通块会全部失效（因为后面 $d$ 只会更小），否则这些连通块就会发生合并，注意到合并后一个连通块内最少有的金币数小于等于连通块内所有点的限制，所以可以将连通块内所有还没有放过（因为倒过来考虑所以拿金币变成放金币）金币的位置全部放金币，并且满足了前面假设的可以抵达连通块内所有点，所以这个算法是对的，具体维护使用并查集即可，时间复杂度 $O(nm \log^2 nm)$，也可以通过提前预处理出并查集的合并结构做到 $O(nm \log nm)$。

下面给出 $O(nm \log^2 nm)$ 的代码。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn = 2e5+114;
int n,m;
#define pos(x,y) ((x-1)*m+y)
int D[maxn];
int fa[maxn],val[maxn],sz[maxn];
int dx[4]={1,-1,0,0};
int dy[4]={0,0,1,-1};
int d;
vector<int> Pos[maxn];
int found(int u){
    return fa[u]=(fa[u]==u?u:found(fa[u]));
}
bool check(int mid){
    for(int i=1;i<=n*m;i++){
        fa[i]=i,sz[i]=1,val[i]=1e9;
    }
    for(int i=1;i<=n;i++){
        for(int j=1;j<=m;j++){
            if(i==1|i==n||j==1||j==m){
                if(D[pos(i,j)]>=mid) val[pos(i,j)]=mid-1;
            }
        }
    }
    for(int i=d;i>=1;i--){
        for(int id:Pos[i]){
            int x=(id-1)/m+1;
            int y=(id-1)%m+1;
            for(int t=0;t<4;t++){
                int nx=x+dx[t],ny=y+dy[t];
                if(nx>=1&&nx<=n&&ny>=1&&ny<=m&&D[pos(nx,ny)]>=i){
                    int u=pos(x,y),v=pos(nx,ny);
                    if(found(u)!=found(v)){
                        u=found(u),v=found(v);
                        val[u]=min(val[u]>i?(int)1e9:max(0,val[u]-sz[v]),val[v]>i?(int)1e9:max(0,val[v]-sz[u]));
                        sz[u]+=sz[v];
                        fa[v]=u;
                    }
                }
            }
        }
    }
    for(int i=1;i<=n*m;i++){
        if(val[i]==0) return true;
    }
    return false;
}
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>n>>m;
    for(int i=1;i<=n;i++){
        for(int j=1;j<=m;j++){
            cin>>D[pos(i,j)];
            d=max(d,D[pos(i,j)]);
            Pos[D[pos(i,j)]].push_back(pos(i,j));
        }
    }
    int l=0,r=n*m+1;
    while(l+1<r){
        int mid=(l+r)>>1;
        if(check(mid)==true) l=mid;
        else r=mid;
    }
    cout<<l<<"\n";
    return 0;
}
```
