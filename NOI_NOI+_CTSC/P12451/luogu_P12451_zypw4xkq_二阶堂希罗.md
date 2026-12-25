我们分类讨论图中孤立点的数量：

1. 图中孤立点数量大于等于 $2$，即每张图中都有至少一个孤立点。这种情况只需要找出孤立点最少的一张图，他一定缺少了一个孤立点，这张图加上一个孤立点即为原图。注意：这种情况会与全部都是两点一边的情况混淆，因此后者要特判。

2. 图中孤立点数量等于 $1$，即有且仅有一张图没有孤立点，找出这张图后加上一个孤立点即可。

3. 没有孤立点，首先图中一定不全是割点，所以原图连通分量数量即为 $n$ 张图中连通分量数量的最小值。我们考虑对于每张符合连通分量数量条件的图，所有这样的图中最小的连通分量大小一定被割掉了一个点，所以找包含这个最小的连通分量的图，给这个连通分量大小加 $1$ 即为原图。

下附代码：

```cpp
#include<iostream>
#include<cstdio>
#include<vector>
#include<algorithm>
#define int long long
using namespace std;
int n,m[305],siz[305],isl[305],mn=1e18,vis[305],cnt,mnsiz=1e18,tot;
vector<int>s[305],c[305];
void dfs(int x){
    vis[x]=1;cnt++;
    for(int i=0;i<s[x].size();i++){
        int y=s[x][i];
        if(!vis[y]) dfs(y);
    }
}
signed main(){
    cin>>n;
    for(int i=1;i<=n;i++){
        cin>>m[i];
        for(int j=1;j<n;j++) s[j].clear(),vis[j]=0;
        for(int j=1;j<=m[i];j++){
            int x,y;cin>>x>>y;
            s[x].push_back(y);
            s[y].push_back(x);
        }
        for(int j=1;j<n;j++){
            if(!vis[j]){
                cnt=0;dfs(j);
                siz[i]++,c[i].push_back(cnt);
                if(cnt==1) isl[i]++;
            }
        }
        if(isl[i]==1) tot++;
        mn=min(mn,isl[i]);mnsiz=min(mnsiz,siz[i]);
        sort(c[i].begin(),c[i].end());
    }
    if(tot==n){
        cout<<n/2<<endl;
        for(int i=1;i<=n/2;i++) cout<<2<<' ';
        cout<<endl;
        return 0;
    }
    if(mn>0){
        for(int i=1;i<=n;i++){
            if(isl[i]==mn){
                cout<<c[i].size()+1<<endl;
                cout<<1<<' ';
                for(int j=0;j<c[i].size();j++) cout<<c[i][j]<<' ';
                cout<<endl;
                break;
            }
        }
    }else{
        int res=0,id=0;
        for(int i=1;i<=n;i++){
            if(isl[i]==0){
                res++,id=i;
            }
        }
        if(res==1){
            cout<<c[id].size()+1<<endl;
            cout<<1<<' ';
            for(int j=0;j<c[id].size();j++) cout<<c[id][j]<<' ';
            cout<<endl;
            return 0;
        }
        res=1e18,id=0;
        for(int i=1;i<=n;i++){
            if(siz[i]==mnsiz){
                if(res>c[i][0]) res=c[i][0],id=i;
            }
        }
        c[id][0]++,sort(c[id].begin(),c[id].end());
        cout<<c[id].size()<<endl;
        for(int i=0;i<c[id].size();i++) cout<<c[id][i]<<' ';
        cout<<endl;
    }
    return 0;
}
```
