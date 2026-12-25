好久没写题解了，估值更是掉下 $300$。

网络流，最小割。

我们把源点连向每个中转站，边的最大流量为中转站的投入成本，割掉此边表示购买中转站。

我们再把每个用户群连向汇点，边的最大流量为用户群的收益，割掉表示不满足用户群中转要求。

我们再考虑每个用户群的限制条件，我们从一个中转站来看。首先，中转站与源点的边不割表示没买该中转站。其次，用户群与汇点的边不割则表示用户群满足中转要求。很显然，这 $2$ 条边至少割一个，于是我们可以把中转站与用户群建一个边权为无限的边即可。最后，答案为所有用户群的收益减去最小割。

AC 代码：

```cpp
#include <bits/stdc++.h>
using namespace std;
int n,m,y;
long long z,x;
int tot=1,bg[55005],N[55005],o;
struct S{
    int nxt,to;
    long long val;
}s[310005];
void add(int x,int y,long long z){
    s[++tot].nxt=bg[x];
    s[tot].val=z;
    s[tot].to=y;
    bg[x]=tot;

    s[++tot].nxt=bg[y];
    s[tot].val=0;
    s[tot].to=x;
    bg[y]=tot;
}
long long dis[55005];
bool bfs(){
    queue<int> q;
    q.push(1);
    memset(dis,0x3f,sizeof(dis));
    dis[1]=1; N[1]=bg[1];
    while(!q.empty()){
        int h=q.front(); q.pop();
        for(int j=bg[h];j;j=s[j].nxt)
            if(s[j].val&&dis[s[j].to]==dis[0]){
            N[s[j].to]=bg[s[j].to];
                dis[s[j].to]=dis[h]+1;
                q.push(s[j].to);
                if(s[j].to==n) return 1;
            }
    }
    return 0;
}
long long ans;
long long dfs(int x,long long minn){
    if(x==n) return minn;
    long long sum=0;bool f=0;
    for(int &j=N[x];j&&minn;j=s[j].nxt)
        if(s[j].val&&dis[s[j].to]==dis[x]+1){
            f=1;
            long long k=dfs(s[j].to,min(minn,s[j].val));
            if(!k) continue;
            s[j].val-=k;
            s[j^1].val+=k;
            sum+=k;
            minn-=k;
        }
    return sum;
}
int main(){
    long long Ans=0;
    scanf("%d%d",&n,&m);
    for(int i=1;i<=n;i++) scanf("%lld",&z),add(1,i+1,z);
    for(int i=1;i<=m;i++){
        scanf("%d%d%lld",&x,&y,&z);
        add(n+1+i,n+m+2,z);
        add(x+1,i+n+1,0x3f3f3f3f3f3f3f3f);
        add(y+1,i+n+1,0x3f3f3f3f3f3f3f3f);
        Ans+=z;
    }
    n=n+m+2;
    while(bfs()) ans+=dfs(1,dis[0]);
    printf("%lld",Ans-ans);
    return 0;
}
```
