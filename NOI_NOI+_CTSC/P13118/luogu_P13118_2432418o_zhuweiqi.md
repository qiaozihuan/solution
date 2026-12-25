我愿称之为神题。就凭这道题的细节程度我认为评紫都不过分。

首先，这题大致的一个思路并不难：先缩点，然后做一遍拓扑排序，如果能够生产无限的金属则标记为 $-1$。所以我们先来解决判无限的问题。

易错点 $1$：认为只要这个强连通分量点数大于一个且这个强连通分量里面有金属原料，则这个强连通分量所有金属都能够无限生产。

原因：假如这个强连通分量是由一个环构成的，我们发现强连通分量内部的金属该生成多少还是只能生成多少，并不能做到无限生产（容易证明这个条件是**充要**的）。但无论如何**其后继节点一定可以无限生产**。

解决方案：可以判断强连通分量内部边数与点数的大小关系，因为每个点原来的两条边中一定有一条是内部边（假设强连通分量大小大于一，等于一后面会说），所有假如一个点的两条边全是内部边，强连通分量必不可能由一个环构成。

易错点 $2$：自环边的处理。

解决方案：若一个点有自环且其是独立的一个强连通分量，则打标记归为上述情况处理。否则，说明其两条边都是内部边，已经被归为了非单环构成的强连通分量处理。

易错点 $3$：有无金属原料的处理。

原因：由于答案需要取模，取模之后金属数量有可能变为 $0$，但实则是有原料的，需要单开一个布尔数组解决。实测数据中真有卡这种情况的。

**数组较多又是多测，所以记得仔细清空。**

Code：（代码稍微丑了点，见谅）


```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N=100002,mod=1e9+7;
vector<int> e[N];
int num=0,tp=0,a[N],sd[N],dfn[N],low[N],s[N],ins[N],siz[N],rd[N],fg[N],dh[N],hav[N];
ll cnt[N];
struct edge{
	int x,y;
}ee[N<<1];
void Tarjan(int x){
	low[x]=dfn[x]=++num;
	s[++tp]=x,ins[x]=1;
	for(auto y:e[x]){
		if(!dfn[y]){
			Tarjan(y);
			low[x]=min(low[x],low[y]);
		}
		else if(ins[y]) low[x]=min(low[x],dfn[y]);
	}
	if(dfn[x]==low[x]){
		int y;cnt[x]=siz[x]=0;
		while(y=s[tp]){
			sd[y]=x,cnt[x]+=a[y],ins[y]=0,tp--,siz[x]++;
			if(y==x) break;
		}
	}
	return;
}
queue<int> q;
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	int T;
	cin>>T;
	for(int cas=1;cas<=T;cas++){
		int n;
		cin>>n;
		for(int i=1;i<=n;i++){
			int x,y;
			cin>>x>>y;
			if(i==x || i==y) dh[i]=1;
			e[i].emplace_back(x);
			e[i].emplace_back(y);
			ee[(i<<1)-1].x=ee[i<<1].x=i;
			ee[(i<<1)-1].y=x,ee[i<<1].y=y;
		}
		for(int i=1;i<=n;i++) cin>>a[i];
		for(int i=1;i<=n;i++) if(!dfn[i]) Tarjan(i);
		for(int i=1;i<=(n<<1);i++) ee[i].x=sd[ee[i].x],ee[i].y=sd[ee[i].y];
		for(int i=1;i<=n;i++) e[i].clear(),rd[i]=0;
		for(int i=1;i<=(n<<1);i++){
			int x=ee[i].x,y=ee[i].y;
			if(x!=y){
				e[x].emplace_back(y);
				rd[y]++;
			}
			else if(i%2==1 && ee[i+1].x==ee[i+1].y) fg[x]=1;
		}
		for(int i=1;i<=n;i++) if(sd[i]==i && !rd[i]) q.push(i);
		while(!q.empty()){
			int x=q.front();q.pop();
			hav[x]=hav[x]|(cnt[x]!=0);
			if(siz[x]>1 && hav[x] && fg[x]) cnt[x]=-1;
			bool unl=0;
			if(hav[x] && (dh[x] || siz[x]>1) || cnt[x]==-1) unl=1;
			if(x==1) break;
			for(auto y:e[x]){
				if(unl) cnt[y]=-1;
				else if(cnt[y]!=-1) cnt[y]=(cnt[x]+cnt[y])%mod;
				if(!--rd[y]) q.push(y);
				hav[y]=hav[y]|hav[x];
			}
		}
		cout<<"Case #"<<cas<<": ";
		if(cnt[1]==-1) cout<<"UNBOUNDED\n";
		else cout<<cnt[1]%mod<<"\n";
		while(!q.empty()) q.pop();
		for(int i=1;i<=n;i++) e[i].clear(),dfn[i]=0,fg[i]=0,dh[i]=0,hav[i]=0;
	}
	return 0;
}
```
