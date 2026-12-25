写起来挺麻烦的一道题目。

首先因为第一问要求最短路，先跑一边 Dijkstra，又因为第二问依赖于最短路，所以再建出最短路图。

对于 $u$ 连向 $v$ 的边，如果在最短路图上，设 $dis_i$ 表示 $1$ 到 $i$ 最短路长，则 $dis_u+w=dis_v$。

建出最短路图后，发现对于每条铁路，一定是一段一段出现在最短路图上的。

考虑设 $dp_i$ 表示终点为 $i$ 时的答案。

对于出现在最短路图上的一段铁路，设它的路径长前缀和数组为 $sum$。

考虑铁路子段 $[l,r]$，可以转移 $dp_r=\max(dp_r,dp_l+(sum_r-sum_l)^2)$。

考虑转移后效性，发现一定是 $dis$ 小的向大的转移，所以按 $dis$ 考虑从小到大枚举点并通过已有数据转移。

现在的复杂度为 $O(m \log m + n^2)$，分别是最短路和转移部分的代价，考虑优化。

发现转移式是经典斜率优化的式子，所以可以用李超线段树优化。

具体地，将每条铁路上的每段连续铁路拆开成不同的铁路，然后记录每个点属于哪些铁路，并对于每段新铁路开李超线段树。

枚举到每个点时，就先在自己可能被更新的李超线段树取值更新，再对这些李超线段树去进行更新。

现在复杂度为 $O(m \log m + n \log V)$，可以通过，代码如下：

~~~cpp
#include<bits/stdc++.h>
using namespace std;
#define N 2000005
#define int long long
#define INF 0x3f3f3f3f3f3f3f3f
bool vis[N];
queue<int> que;
vector<int> num[N],w[N];
vector<pair<int,int>> v[N],in[N];
int n,m,cnt,s[N],d[N],dp[N],rt[N];
priority_queue<pair<int,int>,vector<pair<int,int>>,greater<>> q;
struct Lichao_segment_tree{
	struct line{int k,b;}l[N];
	int cnt=0,lcnt=0,tr[N<<5],ls[N<<5],rs[N<<5];
	void init(){
		fill(tr+1,tr+cnt+1,0),fill(ls+1,ls+cnt+1,0);
		fill(rs+1,rs+cnt+1,0),cnt=lcnt=0,l[0]={0,-INF};
	}
	int calc(int num,int x){return l[num].k*x+l[num].b;}
	void upd(int num,int l,int r,int &p){
		if(!p)  p=++cnt;
		int mid=(l+r)>>1;
		if(calc(num,mid)>calc(tr[p],mid))  swap(num,tr[p]);
		if(calc(num,l)>calc(tr[p],l))  upd(num,l,mid,ls[p]);
		if(calc(num,r)>calc(tr[p],r))  upd(num,mid+1,r,rs[p]);
	}
	void insert(int k,int b,int i){l[++lcnt]={k,b},upd(lcnt,0,1000000000,rt[i]);}
    int query(int x,int p,int l=0,int r=1000000000){
        if(x<l||r<x||!p)  return -INF;
        int mid=(l+r)>>1,sum=calc(tr[p],x);
        if(l==r)  return sum;
        return max({sum,query(x,ls[p],l,mid),query(x,rs[p],mid+1,r)});
    }
}LCT;
void dijkstra(int s){
    memset(d,0x3f,sizeof d),q.emplace(d[s]=0,s);
    while(!q.empty()){
        auto [sum,num]=q.top();q.pop();
        if(vis[num])  continue;
        vis[num]=1,que.push(num);
        for(auto [x,w]:v[num])
            if(d[x]>sum+w)
                q.emplace(d[x]=sum+w,x);
    }
}
signed main(){
    scanf("%lld%lld",&n,&m);
    for(int i=1;i<=m;i++){
        scanf("%lld",&s[i]);
        auto &num=::num[i],&w=::w[i];
        num.resize(s[i]+2,0),w.resize(s[i]+1,0);
        for(int j=1;j<=s[i]+1;j++){
            scanf("%lld",&num[j]);
            if(j!=s[i]+1)  scanf("%lld",&w[j]);
        }
        for(int j=1;j<=s[i];j++)
            v[num[j]].emplace_back(num[j+1],w[j]);
    }
    dijkstra(1),LCT.init();
    for(int i=1;i<=m;i++){
        int now=0,dis=0;
        auto &num=::num[i],&w=::w[i];
        for(int j=1;j<=s[i];j++){
            if(d[num[j]]+w[j]!=d[num[j+1]]){now=dis=0;continue;}
            if(!now)  now=++cnt,in[num[j]].emplace_back(cnt,0);
            dis+=w[j],in[num[j+1]].emplace_back(cnt,dis);
        }
    }
    while(!que.empty()){
        int x=que.front();que.pop();
        for(auto [num,dis]:in[x])
            dp[x]=max(dp[x],LCT.query(dis,rt[num])+dis*dis);
        for(auto [num,dis]:in[x])
            LCT.insert(-2*dis,dp[x]+dis*dis,num);
    }
    printf("%lld %lld\n",d[n],dp[n]);
}
~~~
