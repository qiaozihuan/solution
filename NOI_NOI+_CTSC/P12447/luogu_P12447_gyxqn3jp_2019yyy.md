来点乱搞。

思路很简单，对于现在已经做好的一棵树，你要往上面新放一个点，只需要从根开始二叉搜索。

总共只会遇到三种情况：

1. 这个点只有一个儿子，直接向下跑。
2. 这个点有两个儿子，比较一下它们，取离要添加的点较近的向下搜索。
3. 这个点有三个儿子，任取两个儿子比较，如果它们距离相等，则取第三个，否则取较近的。

由于这么做还需要知道我们到没到因该向上挂点的那一层，所以我们需要跑出深度来。

具体做法就是利用排序，用 $O(n \log n)$ 次操作，把 $dep$ 的先后顺序跑出，再依次前后比较一遍，得到 $dep$ 大小。

有些点它没有儿子在你要放的点的上一层，它们根本不用考虑，这样我们可以减少比较次数。

不知道为什么比较次数是对的，但感性的想确实比较优，跳过了所有单个儿子的链，使在树的真正有用的深度在大约 $O(\log)$ 。

```cpp
#include<bits/stdc++.h>
using namespace std;
int a[110000],cnt,dep[110000],lowdep[110000];
int query(int x,int y,int z){
    cout<<"? "<<x<<" "<<y<<" "<<z<<endl;
    int res;cin>>res;
    return res;
}
bool cmp(int x,int y){ return query(1,x,y)==1; }
vector<int> g[110000];
vector<pair<int,int> > ans;
int dfs(int now,int x){
    lowdep[x]=dep[now];
    if(dep[x]+1==dep[now]) return x;
    vector<int> f;
    for(auto to:g[x]) if(lowdep[to]>=dep[x]-1) f.push_back(to);
    if(f.size()==1) return dfs(now,f[0]);
    if(f.size()==2){
        int t=query(now,f[0],f[1]);
        if(t==1) return dfs(now,f[0]);
        else return dfs(now,f[1]);
    }
    if(f.size()==3){
        int t=query(now,f[0],f[1]);
        if(t==0) return dfs(now,f[2]);
        else if(t==1) return dfs(now,f[0]);
        else return dfs(now,f[1]);
    }
    return -0721;
}
int main(){
    int n;cin>>n;
    for(int i=1;i<=n;i++) a[i]=i;
    sort(a+2,a+n+1,cmp);lowdep[a[2]]=dep[a[2]]=++cnt;
    for(int i=3;i<=n;i++){
        if(query(1,a[i-1],a[i])==1) cnt++;
        lowdep[a[i]]=dep[a[i]]=cnt;
    }
    for(int i=2;i<=n;i++){
        int fa=dfs(a[i],1);
        g[fa].push_back(a[i]),ans.push_back({fa,a[i]});
    }
    cout<<"!"<<endl;
    for(auto now:ans) cout<<now.first<<" "<<now.second<<endl;
    return 0;
}
```
