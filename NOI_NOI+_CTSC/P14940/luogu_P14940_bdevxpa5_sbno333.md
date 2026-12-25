考虑二分答案。

这时候就是 $1$ 点无数人，$t$ 时刻内到达 $n$ 的是否超过 $c$。

再脱掉二分答案。

这时候就是 $1$ 点无数人，最短时间内到达 $n$ 的超过 $c$。

现在我们注意到流量个距离，所以和网络流最短路脱不了关系。

如果我们要求时刻 $t$ 内完成春运。

那么一条边有用当且仅当 $1$ 到 $n$ 最短的经过这条边的最短路在 $t$ 以内。

我们因为 $1$ 无限个人了，所以考虑贪心就是没时刻大家都争先恐后向外冲。

考虑计算在 $t$ 时刻时到达 $n$ 的人个数。

处于乱搞，我们把所有有用边拿到一起跑一边网络流即可。

```cpp
#include<bits/stdc++.h>
#define int __int128
using namespace std; 
struct st{
	int v,ne,w;	
}sd[2000009];
int inn=1;
int h[2000009];
int s,t;
int m,n;
int ans;
bool vis[2000009];
bool kkk;
int cc[2000009];
int dfs(int tt,int ll){
	if(ll==0||vis[tt]^kkk){
		return 0;
	}
	if(tt==t){
		return ll;
	}
	vis[tt]=!vis[tt];
	int sb;
	sb=ll;
	for(int i=h[tt];i;i=sd[i].ne){
		if(!(vis[sd[i].v]^kkk)&&sd[i].w&&cc[sd[i].v]==cc[tt]+1){
			int kk;
			kk=dfs(sd[i].v,min(ll,sd[i].w));
			ll-=kk;
			sd[i].w-=kk;
			sd[i^1].w+=kk;
			if(ll<=0){
				break;
			}
		}
	}
	vis[tt]=!vis[tt];
	return sb-ll;
}
bool bfs(){
	for(int i=1;i<=n;i++){
		cc[i]=2e18;
	}
	cc[s]=1;
	queue<int> q;
	q.push(s);
	while(q.size()){
		int rt;
		rt=q.front();
		q.pop();
		for(int i=h[rt];i;i=sd[i].ne){
			if(cc[sd[i].v]>cc[rt]+1&&sd[i].w){
				cc[sd[i].v]=cc[rt]+1;
				q.push(sd[i].v);
			}
		}
	}
	return cc[t]<=1.5e18;
}
void add(int u,int v,int w){
	sd[++inn].w=w;
		sd[inn].v=v;
		sd[inn].ne=h[u];
		h[u]=inn;
		swap(u,v);
		sd[++inn].w=0;
		sd[inn].v=v;
		sd[inn].ne=h[u];
		h[u]=inn;
}
vector<int> ss[1000009];
vector<int> ww[1000009];
int dicnic(){
	int ans;
	ans=0;
	for(int i=1;i<=n;i++){
		h[i]=0;
	}
	for(int i=1;i<=inn;i++){
		sd[i]={0,0,0};
	}
	inn=0;
	for(int i=1;i<=n;i++){
		for(int j=0;j<ss[i].size();j++){
			add(i,ss[i][j],ww[i][j]);
		}
	}
	while(bfs()){
		ans+=dfs(s,1e16);
	}
	return ans;
}
int uu[1000009];
int vv[1000009];
int tt[1000009];
int ll[1000009];
int dis[309][309];
struct dog{
	int u,v,w,l;
}aa[1000009];
int znn;
bool cmp(dog a1,dog a2){
	return a1.w<a2.w;
}
signed main(){
	int c;
	long long nnn,mmm,ccc;
	cin>>nnn>>mmm>>ccc;
	n=nnn,m=mmm,c=ccc;
	s=1,t=n;
	memset(dis,0x3f,sizeof(dis));
	for(int i=1;i<=m;i++){
		long long a,b,c,d;
		cin>>a>>b>>c>>d;
		uu[i]=a,vv[i]=b,ll[i]=c,tt[i]=d;
		if(ll[i]==0){
			m--,i--;
			continue;
		}
		dis[uu[i]][vv[i]]=min(dis[uu[i]][vv[i]],tt[i]);
	}
	for(int i=1;i<=n;i++){
		dis[i][i]=0;
	}
	for(int k=1;k<=n;k++){
		for(int i=1;i<=n;i++){
			for(int j=1;j<=n;j++){
				dis[i][j]=min(dis[i][j],dis[i][k]+dis[k][j]);
			}
		}
	}if(dis[1][n]>1e18){
		cout<<-1<<endl;
		return 0;
	}
	for(int i=1;i<=m;i++){
		aa[++znn]={uu[i],vv[i],tt[i]+dis[vv[i]][n]+dis[1][uu[i]],ll[i]};
	}
	sort(aa+1,aa+1+m,cmp);
	int zz;
	zz=0;
	int ans;
	ans=0;
	int sm;
	sm=0;
	while(1){
		int s;
		s=dicnic();
		if(zz<n&&s*(aa[zz+1].w-aa[zz].w)<c){
			c-=s*(aa[zz+1].w-aa[zz].w);
			ans=aa[zz+1].w;
			zz++;
			ss[aa[zz].u].push_back(aa[zz].v);
			ww[aa[zz].u].push_back(aa[zz].l);
			sm+=aa[zz].l;
			int gg;
			gg=zz;
			while(zz<n&&aa[zz+1].w==aa[gg].w){
				++zz;
				ss[aa[zz].u].push_back(aa[zz].v);
				ww[aa[zz].u].push_back(aa[zz].l);
			}
		}else{
			ans+=(c+s-1)/s-1;
			break;
		}
	}
	
	cout<<(long long)ans;
	return 0;
}
```
