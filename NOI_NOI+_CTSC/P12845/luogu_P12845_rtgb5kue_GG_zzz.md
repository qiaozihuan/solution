## 暴力做法

可以将炸弹爆炸分为 $3$ 种情况：

- 当前炸弹炸不到任何其他炸弹。

- 当前炸弹可炸到其他炸弹，但其他炸弹炸不到当前炸弹。

- 当前炸弹可炸到其他炸弹，且可以互相引爆。

显然第三种情况包含前两种情况，所以可以根据引爆关系来建图，然后图中可能有环,所以还要缩点，最后删掉不用的树边，找入度为 $0$ 的点就行了。

## 线段树存图做法

因为暴力做法，会连很多不必要的边，所以用上线段树存图优化就过了。

```cpp
#include<bits/stdc++.h>
using namespace std;
int a[800010],b[800010],id2[800010],c[800010],n,m,p,top,ans,scc[800010],tp,low[800010],dfn[800010],vis[800010],tot=0,id[800010],ti,v[800010],s[800010],idx[800010];
vector<int> e[800010],e2[800010];
void bu(int u,int l,int r,int la){
	tot=max(tot,u);
	if(la!=0){
		e[la].push_back(u);
	}
	if(l==r){
		return ;
	}
	int mid=(l+r)/2;
	bu(u*2,l,mid,u);
	bu(u*2+1,mid+1,r,u);
}
void q(int p,int u,int l,int r,int L,int R){
	if(p==u)return;
	if(L<=l&&R>=r){
		e[p].push_back(u);
		vis[u]=1;
		return;
	}
	int mid=(l+r)/2;
	if(mid>=L) q(p,u*2,l,mid,L,R);
	if(mid+1<=R) q(p,u*2+1,mid+1,r,L,R);
}
void dfs(int t){
	dfn[t]=low[t]=++ti;
	v[t]=1;
	s[++top]=t;
	for(int i=0;i<e[t].size();i++){
		if(!dfn[e[t][i]]){
			dfs(e[t][i]);
			low[t]=min(low[t],low[e[t][i]]);
		}else if(v[e[t][i]]){
			low[t]=min(low[t],dfn[e[t][i]]);
		}
	}
	if(low[t]==dfn[t]){
		ans++;
		while(top){
			int vi=s[top--];
			v[vi]=0;
			id[vi]=ans;
			if(vi==t)break;
		}
	}
	return ;
}
void check(int x,int l,int r,bool f){
	if(vis[x]==0&&f==0) idx[x]=1;
	else if(vis[x]==1) f=1;
	if(l==r) return;
	int mid=(l+r)/2;
	check(x*2,l,mid,f);
	check(x*2+1,mid+1,r,f);
}
int main(){
	cin>>n;
	int mx=-1;
	for(int i=1;i<=n;i++){
		cin>>a[i]>>b[i]>>c[i];
		a[i]++;
		mx=max(mx,a[i]+c[i]);
	}
	int len=1;
	while(len<mx)len*=2;
	bu(1,1,len,0);
	for(int i=1,j=len;i<=len;i++,j++){
		id2[i]=j;
	}
	for(int i=1;i<=n;i++){
		vis[id2[a[i]]]=1;
		q(id2[a[i]],1,1,len,a[i]-b[i],a[i]+c[i]);
	}
	check(1,1,len,0);
//	cout<<tot<<endl;
//	for(int i=1;i<=tot;i++) cout<<vis[i]<<" ";
//	cout<<endl;
	for(int i=1;i<=tot;i++)if(!dfn[i]&&idx[i]==0)dfs(i);
	memset(vis,0,sizeof vis);
	for(int i=1;i<=tot;i++){
		if(idx[i]==1) continue;
		for(auto x:e[i]){
			if(id[x]==id[i]) continue;
			vis[id[x]]++;
		}
	}
	int sum=0;
	for(int i=1;i<=ans;i++){
		if(vis[i]==0){
			sum++;
		}
	}
	cout<<sum;
	return 0;
}
```
