好题。

首先我们要想到先混一混部分分，考虑完全图的情况。

我们要删掉一些边，使得删掉边之后还能通过未删除的边来复原这张图。想到，我们构建新边的基础单位是一个长为 $4$ 的环。那么我们就把完全图删到所有点都只在一个长度不大于 $4$ 环中，如下图：

![](https://cdn.luogu.com.cn/upload/image_hosting/r29vyyi8.png)

计算得到我们要删掉的边数就是 $m-n-\lfloor \frac{n-3}{2} \rfloor$。

我们将这个结论带到整道题中。感觉这个有点困难啊，会不会出现很多极大完全子图缠绕在一起之类的困难情况。但是本题性质很好，两个极大完全子图**不会同时包含同一条边**。若两个极大完全子图包含同一条边，则两张子图的点会互相连边。

我们继续考虑，如果一条边不在一个极大完全子图当中，能不能被删除。我们再生边的基础条件是一个长度为 $4$ 的环，如果这条边不处于极大完全子图当中，那么连接的两个点就不会处在同一个长度为 $4$ 的环中，也就不可再生。故我们只需要统计极大完全子图的答案。

最后只需要统计每一个极大完全子图了，性质很好所以我们可以直接通过一条边向外拓展，找到一个可以和当前完全子图组成完全子图的点就把他加入，则最后的完全子图一定极大。一条边只会处在一个极大完全子图内，标记经过的边以避免重复。

于是就做完了，好题。下为代码：

::::info[代码嘟嘟嘟]
```cpp
#include<iostream>
#include<cstdio>
#include<vector>
#include<bitset>
#define int long long
#define PII pair<int,int>
using namespace std;
int n,m,vis[114514],v[1005][1005];
vector<int>s[114514];
PII e[114514];
bitset<1005>bt[1005];
signed main(){
    // freopen("flower.in","r",stdin);
    // freopen("flower.out","w",stdout);
    cin>>n>>m;
    for(int i=1;i<=m;i++){
        int x,y;cin>>x>>y;
        e[i]={x,y};
        s[x].push_back(y);
        s[y].push_back(x);
        bt[x][y]=1;bt[y][x]=1;
        v[x][y]=v[y][x]=i;
    }
    // cout<<max(0ll,m-(n+(n-3)/2));
    int ans=0;
    for(int i=1;i<=m;i++){
        int siz=2;
        if(vis[i]) continue;
        bitset<1005>res;res.reset();res[e[i].first]=1;res[e[i].second]=1;
        vector<int>p;p.clear();p.push_back(e[i].first);p.push_back(e[i].second);
        vis[i]=1;
        for(int j=1;j<=n;j++){
            if((res&bt[j])==res){
                for(auto x:p) vis[v[j][x]]=1;
                siz++;res[j]=1;p.push_back(j);
            }
        }
        if(siz>=4){
            ans+=(siz*(siz-1)/2-((siz+(siz-3)/2)));
        }
    }
    cout<<ans<<endl;
    return 0;
}
```

::::
