模拟赛场上没有看到平面图的性质，直接想出了一个 $O(n\sqrt{n})$ 的做法。

首先，我们只需要处理出每条边被删除的时间，就可以进行整体二分和倒着做并查集做到 $O(q\log k\alpha(n))$了。

如何处理呢？我们发现一个做法是每次修改就是枚举与那个点相邻的点来做。

但这是 $O(n^2)$ 的。

考虑根号分治，对于度数 $\le \sqrt{m}$ 的点，可以直接暴力枚举。

对于度数 $>\sqrt{m}$ 点怎么办呢？

首先，对于度数 $>\sqrt{m}$ 的两点相连，我们也可以暴力枚举来处理，因为这里点数最多只有 $\sqrt{m}$ 个。

那就考虑度数 $\le \sqrt{m}$ 和度数 $>\sqrt{m}$ 的边怎么处理了。

我们可以尝试在度数小的点修改时将这个点上一次修改到现在的贡献算出来。

怎么算呢？

尝试求出度数大的点的度数在这个时间轴的区间的最大值和最小值就行了。

然后如果最大值或者最小值可以使电线断掉了了，我们就可以在时间轴上二分找出第一个断掉的位置。

因为一条电线只会断一次，二分的总复杂度最多是 $O(m\log k)$，所以我们现在只需要求出一个时间轴的区间的最大值和最小值了。

发现因为修改最多只有 $k$ 个，所以我们对每个点的时间轴上的值最多会构成 $O(k)$ 个颜色段。

那么我们直接使用 st 表来维护区间最大值和最小值就可以 $O(1)$ 查询了！

时间复杂度 $O(k\sqrt{m}+m\log k+q\log k\alpha(n))$。

实现上有一堆细节，比如你需要在所以操作做完之后再枚举每个度数 $\le \sqrt{m}$ 的点来计算它最后一次操作之后与度数大的点的贡献。

::::info[代码太长了，就直接用折叠框了]

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int n,m,k,q,x[500010],y[500010],T,L[500010],v[500010],h[500010],H[500010],mx[21][500010],mn[21][500010],lg[500010],idx;
int hh[500010];
vector<int>e[500010],val[500010],fx[500010];
vector<int>upd[500010],t[500010],id[500010],dt[500010],TM[500010],tmd[500010];
int updcnt[500010],ltmd[500010];
inline int ask_min(int l,int r){
	int k=lg[r-l+1];
	if(hh[mn[k][l]]>hh[mn[k][r-(1<<k)+1]]) return mn[k][r-(1<<k)+1];
	else return mn[k][l];
}
inline int ask_max(int l,int r){
	int k=lg[r-l+1];
	if(hh[mx[k][l]]<hh[mx[k][r-(1<<k)+1]]) return mx[k][r-(1<<k)+1];
	else return mx[k][l];
}
vector<int>LL,RR,q1,q2;
vector<vector<int> >QQ;
vector<int>LLL,RRR;
vector<vector<int> >QQQ;
int U[500010],V[500010],fa[500010],siz[500010],ans[500010];
inline int find(int x){
	if(x==fa[x]) return x;
	return fa[x]=find(fa[x]);
}
inline void join(int x,int y){
	x=find(x),y=find(y);
	if(x==y) return;
	if(siz[x]<siz[y]) fa[x]=y,siz[y]+=siz[x];
	else fa[y]=x,siz[x]+=siz[y];
}
vector<pair<int,pair<int,int>> >P;
inline void solve(){
	cin>>n,idx=1,LL.clear(),RR.clear(),QQ.clear(),q1.clear(),P.clear();
	for(int i=1;i<=n;i++) cin>>x[i]>>y[i]
		,e[i].clear(),val[i].clear(),upd[i].clear(),H[i]=hh[i]=updcnt[i]=ltmd[i]=0
			,tmd[i].clear(),dt[i].clear(),t[i].clear(),id[i].clear(),TM[i].clear(),fx[i].clear();
	cin>>m,T=sqrt(m);
	for(int i=1;i<=m;i++){
		int u,v,l;
		cin>>u>>v>>l;
		l=sqrtl(l*l-(x[u]-x[v])*(x[u]-x[v])-(y[u]-y[v])*(y[u]-y[v]))+1e-10;
		e[u].push_back(v),e[v].push_back(u);
		val[u].push_back(l),val[v].push_back(l);
		TM[u].push_back(0),TM[v].push_back(0);
		fx[u].push_back(e[v].size()-1),fx[v].push_back(e[u].size()-1);
	}
	cin>>k;
	for(int i=2;i<=k;i++) lg[i]=lg[i>>1]+1;
	for(int i=1;i<=k;i++) cin>>v[i]>>h[i],H[v[i]]+=h[i],upd[v[i]].push_back(H[v[i]]),tmd[v[i]].push_back(i);
	for(int i=1;i<=n;i++){
		L[i]=idx,idx+=upd[i].size();
		for(int j=0;j<upd[i].size();j++) hh[L[i]+j]=upd[i][j],mn[0][L[i]+j]=mx[0][L[i]+j]=L[i]+j;
	}
	for(int k=1;k<=20;k++) for(int i=1;i+(1<<k)-1<=::k;i++){
		if(hh[mx[k-1][i]]>=hh[mx[k-1][i+(1<<(k-1))]]) mx[k][i]=mx[k-1][i];
		else mx[k][i]=mx[k-1][i+(1<<(k-1))];
		if(hh[mn[k-1][i]]<=hh[mn[k-1][i+(1<<(k-1))]]) mn[k][i]=mn[k-1][i];
		else mn[k][i]=mn[k-1][i+(1<<(k-1))];
	}
	for(int i=1;i<=n;i++){
		H[i]=0;
		if(e[i].size()<=T)
			for(int j=0;j<e[i].size();j++) if(e[e[i][j]].size()>T) t[i].push_back(0),id[i].push_back(j);else;
		else{
			for(int j=0;j<e[i].size();j++) if(e[e[i][j]].size()>T) dt[i].push_back(j);
		}
	}
	for(int i=1;i<=k;i++){
		H[v[i]]+=h[i],updcnt[v[i]]++;
		if(e[v[i]].size()<=T){
			int ccc=0;
			for(int j=0;j<e[v[i]].size();j++){
				if(TM[v[i]][j]){
					if(e[e[v[i]][j]].size()>T) ccc++;
					continue;
				}
				if(e[e[v[i]][j]].size()<=T)
					if(abs(H[v[i]]-H[e[v[i]][j]])>val[v[i]][j]) TM[v[i]][j]=i;else;
				else{
					if(updcnt[e[v[i]][j]]==0){
						if(abs(H[v[i]]-h[i])>val[v[i]][j]) TM[v[i]][j]=ltmd[v[i]];
						continue;
					}
					int MN=ask_min(L[e[v[i]][j]]+max(1ll,t[v[i]][ccc])-1,L[e[v[i]][j]]+updcnt[e[v[i]][j]]-1)
						,MX=ask_max(L[e[v[i]][j]]+max(1ll,t[v[i]][ccc])-1,L[e[v[i]][j]]+updcnt[e[v[i]][j]]-1);
					int hv=H[v[i]]-h[i];
					if(t[v[i]][ccc]==0 && abs(hv)>val[v[i]][j]) TM[v[i]][j]=ltmd[v[i]];
					else if(abs(hh[MN]-hv)>val[v[i]][j] || abs(hh[MX]-hv)>val[v[i]][j]){
						int l=L[e[v[i]][j]]+max(1ll,t[v[i]][ccc])-1
							,r=L[e[v[i]][j]]+updcnt[e[v[i]][j]]-1,ans=L[e[v[i]][j]]+updcnt[e[v[i]][j]]-1,mid;
						while(l<=r){
							mid=l+r>>1;
							int mnmn=ask_min(L[e[v[i]][j]]+max(1ll,t[v[i]][ccc])-1,mid),mxmx=ask_max(L[e[v[i]][j]]+max(1ll,t[v[i]][ccc])-1,mid);
							if(abs(hh[mnmn]-hv)>val[v[i]][j] || abs(hh[mxmx]-hv)>val[v[i]][j]) ans=mid,r=mid-1;
							else l=mid+1;
						}
						TM[v[i]][j]=max(ltmd[v[i]],tmd[e[v[i]][j]][ans-L[e[v[i]][j]]]);
					}
					t[v[i]][ccc]=updcnt[e[v[i]][j]];
					ccc++;
				}
			}
		}
		else{
			for(int j=0;j<dt[v[i]].size();j++) if(!TM[v[i]][dt[v[i]][j]] && abs(H[v[i]]-H[e[v[i]][dt[v[i]][j]]])>val[v[i]][dt[v[i]][j]])
				TM[v[i]][dt[v[i]][j]]=i;
		}
		ltmd[v[i]]=i;
	}
	for(int Tt=1;Tt<=n;Tt++){
		if(e[Tt].size()>T) continue;
		int i=k+1;
		v[i]=Tt,h[i]=0;
		if(e[v[i]].size()<=T){
			int ccc=0;
			for(int j=0;j<e[v[i]].size();j++){
				if(TM[v[i]][j]){
					if(e[e[v[i]][j]].size()>T) ccc++;
					continue;
				}
				if(e[e[v[i]][j]].size()<=T)
					if(abs(H[v[i]]-H[e[v[i]][j]])>val[v[i]][j]) TM[v[i]][j]=i;else;
				else{
					if(updcnt[e[v[i]][j]]==0){
						if(abs(H[v[i]]-h[i])>val[v[i]][j]) TM[v[i]][j]=ltmd[v[i]];
						continue;
					}
					int MN=ask_min(L[e[v[i]][j]]+max(1ll,t[v[i]][ccc])-1,L[e[v[i]][j]]+updcnt[e[v[i]][j]]-1)
						,MX=ask_max(L[e[v[i]][j]]+max(1ll,t[v[i]][ccc])-1,L[e[v[i]][j]]+updcnt[e[v[i]][j]]-1);
					int hv=H[v[i]]-h[i];
					if(t[v[i]][ccc]==0 && abs(hv)>val[v[i]][j]) TM[v[i]][j]=ltmd[v[i]];
					else if(abs(hh[MN]-hv)>val[v[i]][j] || abs(hh[MX]-hv)>val[v[i]][j]){
						int l=L[e[v[i]][j]]+max(1ll,t[v[i]][ccc])-1
							,r=L[e[v[i]][j]]+updcnt[e[v[i]][j]]-1,ans=L[e[v[i]][j]]+updcnt[e[v[i]][j]]-1,mid;
						while(l<=r){
							mid=l+r>>1;
							int mnmn=ask_min(L[e[v[i]][j]]+max(1ll,t[v[i]][ccc])-1,mid),mxmx=ask_max(L[e[v[i]][j]]+max(1ll,t[v[i]][ccc])-1,mid);
							if(abs(hh[mnmn]-hv)>val[v[i]][j] || abs(hh[mxmx]-hv)>val[v[i]][j]) ans=mid,r=mid-1;
							else l=mid+1;
						}
						TM[v[i]][j]=max(ltmd[v[i]],tmd[e[v[i]][j]][ans-L[e[v[i]][j]]]);
					}
					t[v[i]][ccc]=updcnt[e[v[i]][j]];
					ccc++;
				}
			}
		}
		else{
			for(int j=0;j<dt[v[i]].size();j++) if(!TM[v[i]][dt[v[i]][j]] && abs(H[v[i]]-H[e[v[i]][dt[v[i]][j]]])>val[v[i]][dt[v[i]][j]])
				TM[v[i]][dt[v[i]][j]]=i;
		}
	}
	for(int i=1;i<=n;i++) for(int j=0;j<e[i].size();j++) if(!TM[i][j]) TM[i][j]=k+1;
	for(int i=1;i<=n;i++) for(int j=0;j<e[i].size();j++) if(i<e[i][j]){
		TM[i][j]=min(TM[i][j],TM[e[i][j]][fx[i][j]]);
		P.push_back({TM[i][j],{i,e[i][j]}});
	}
	sort(P.begin(),P.end());
	cin>>q;
	LL.push_back(1),RR.push_back(k+1);
	for(int i=1;i<=q;i++){
		q1.push_back(i);
		cin>>U[i]>>V[i];
	}
	QQ.push_back(q1);
	while(!LL.empty()){//整体二分 
		LLL.clear(),RRR.clear(),QQQ.clear();
		int tr=P.size()-1;
		for(int i=1;i<=n;i++) fa[i]=i,siz[i]=1;
		for(int i=0;i<LL.size();i++){
			if(LL[i]==RR[i]){
				for(int j=0;j<QQ[i].size();j++) ans[QQ[i][j]]=LL[i];
				continue;
			}
			int mid=((LL[i]+RR[i])>>1)+1;
			while(tr>=0 && P[tr].first>=mid) join(P[tr].second.first,P[tr].second.second),tr--;
			q1.clear(),q2.clear();
			for(int j=0;j<QQ[i].size();j++)
				if(find(U[QQ[i][j]])==find(V[QQ[i][j]])) q1.push_back(QQ[i][j]);
				else q2.push_back(QQ[i][j]);
			LLL.push_back(mid),RRR.push_back(RR[i]),QQQ.push_back(q1);
			LLL.push_back(LL[i]),RRR.push_back(mid-1),QQQ.push_back(q2);
		}
		LL=LLL,RR=RRR,QQ=QQQ;
	}
	for(int i=1;i<=q;i++) if(ans[i]<=k) cout<<ans[i]<<"\n";else cout<<"-1\n";
}
signed main() {
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	int t;
	cin>>t;
	while(t--) solve();
	return 0;
}
```
::::

开了 30s 能过就行，因为我模拟赛写力竭了所以不想卡常就乱写了。

[AC 记录](https://www.luogu.com.cn/record/295443875)。
