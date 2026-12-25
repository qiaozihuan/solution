首先，如果我们第 $k$ 周可以点完，那么 $k + 1$ 是一定可以的，所以可以联想到二分。\
然后可以得出：挑剔的人吃美味的，越挑剔就吃越美味的；而穷人越穷，吃越便宜的。这样是为了避免别人吃不到东西。\
然后思路来了。

# 做法

首先，二分求出第几周。\
判断时，如果剩下的人 $k$ 周已经可以吃光了，肯定成立。\
首先做富人的。把他可以吃掉的食物丢给一个美味度排序的大根堆里，然后让他吃 $k$ 个食物，如果没有那就不吃了。然后我们把富人的剩菜和还没入堆的菜放在一起，按价钱从小到大排序。那么穷人也是一样，把满足条件的入堆，然后吃掉，不够就不吃。\
然后把堆中剩余的和没有入堆的加起来，就是让没有要求的人需要吃的，如果比剩下这些人 $k$ 周吃得少，就是可以的。

# 代码

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
int n,m,p,q,i,t,w,ans,mid,b[200010],c[200010];
struct no{
    int x,y;
    bool operator<(no h)const{
        return this->y<h.y;
    }
}a[200010],pp[200010];
priority_queue<no> qq;
bool cmp(no q,no h){
    return q.x>h.x;
}
bool chat(int k){
    if((n-p-q)*k>=m) return 1;
    while(!qq.empty()) qq.pop();
    int top=1;
    for(int i=1;i<=p;i++){
        while(top<=m&&a[top].x>=b[i]) qq.push(a[top]),top++;
        for(int j=1;j<=k&&!qq.empty();j++) qq.pop();
    }
    int cnt=0;
    while(!qq.empty()) pp[++cnt]=qq.top(),qq.pop();
    for(int i=top;i<=m;i++) pp[++cnt]=a[i];
    sort(pp+1,pp+cnt+1);
    top=1;
    for(int i=1;i<=q;i++){
        while(top<=cnt&&pp[top].y<=c[i]) qq.push(pp[top]),top++;
        for(int j=1;j<=k&&!qq.empty();j++) qq.pop(); 
    }
    return (qq.size()+cnt-top+1)<=(n-p-q)*k;
}
signed main(){
    ios::sync_with_stdio(false);
    cin.tie(NULL);
    cin>>n>>m>>p>>q;
    for(i=1;i<=m;i++) cin>>a[i].x>>a[i].y;
    for(i=1;i<=p;i++) cin>>b[i];
    for(i=1;i<=q;i++) cin>>c[i];
    sort(a+1,a+m+1,cmp);sort(b+1,b+p+1,greater<int>());sort(c+1,c+q+1);
    t=1;w=m;ans=-1;
    while(t<=w){
        mid=t+w>>1;
        if(chat(mid)) ans=mid,w=mid-1;
        else t=mid+1;
    }
    cout<<ans;
    return 0;
}
```
