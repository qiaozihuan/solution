## 大体思路

先不考虑最近的要求，确定可行性。设 $dis(x,y)$ 为小孩 $x$ 与 糖果 $y$ 的距离（蓝色果冻为 $1$ 号），如果 $dis(x,y)\le dis(x,1)$，那么 $x$ 向 $y$ 连一条边。然后有一张二分图，通过匈牙利算法可以判断是否每个小孩都能拿到糖，这样可以判断可行性，但是不能求出每次都能取最近糖果的方案。

关于最近的话，笔者自己在匈牙利时，按照从近到远的顺序匹配，然后就过了？

大概想一下证明。我们一直按照最小的来，如果两小孩碰一起了就会形成一条增广路，而我们开始的小孩本来就是可以直接匹配删掉的，所以删掉后继续匹就可以了。

最终输出时只要是最短的就直接输出，否则扔到最后，等别人拿完了再看情况。

## Code

注意 `long long`。

```cpp
#include<bits/stdc++.h>
#define int long long
#define eb emplace_back
using namespace std;
const int N=1005;
int n,X,ans;
int vis[N],match[N],mat[N];
vector<int> e[N];
struct node{int x,y;}a[N],b[N];
int dis(int i,int j){return (a[i].x-b[j].x)*(a[i].x-b[j].x)+(a[i].y-b[j].y)*(a[i].y-b[j].y);}
bool cmp(int x,int y){return dis(X,x)<dis(X,y);}
int dfs(int x){
	for(int y:e[x]){
		if(vis[y])continue;vis[y]=1;
		if(!match[y]||dfs(match[y]))
			return match[y]=x,1;
	}return 0;
}void solve(){
    cin>>n;
    for(int i=1;i<=n;++i)
        cin>>a[i].x>>a[i].y;
    for(int i=1;i<=n+1;++i)
        cin>>b[i].x>>b[i].y;
    for(int i=1;i<=n;++i){
        int d=dis(i,1);X=i;
        for(int j=2;j<=n+1;++j)
            if(dis(i,j)<=d)
                e[i].eb(j);
        sort(e[i].begin(),e[i].end(),cmp);
    }
    for(int i=1;i<=n;++i)
		memset(vis,0,sizeof(vis)),ans+=dfs(i);
	cout<<(ans==n?"POSSIBLE":"IMPOSSIBLE")<<'\n';
    if(ans==n){
        queue<int> q;
        for(int i=1;i<=n;++i)
            reverse(e[i].begin(),e[i].end()),
            mat[match[i+1]]=i+1,q.push(i);
        memset(vis,0,sizeof(vis));
        while(q.size()){
            int x=q.front();q.pop();
            while(vis[e[x].back()])
                e[x].pop_back();
            if(dis(x,e[x].back())==dis(x,mat[x])){
                cout<<x<<' '<<mat[x]<<'\n',vis[mat[x]]=1;
            }else q.push(x);
        }
    }ans=0;
    for(int i=1;i<=n+1;++i)
        e[i].clear(),match[i]=mat[i]=0;
}signed main(){
	ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    int t;cin>>t;
    for(int i=1;i<=t;++i)
        cout<<"Case #"<<i<<": ",solve();
	return 0;
}
```
