# [P7215](https://www.luogu.com.cn/problem/P7215)     

涉及到连通性，所以考虑使用点分治来求解。每次点分治的时候，钦定分治中心所在的节点是连通的，计算这种颜色的连通块大小。发现一个性质，如果有相同颜色但在当前分治子树外的点，则连通块必定包含上一层分治中心，而这样的贡献已经在上一层被计算了。所以点分治的时候只需要考虑当前分治子树内的点就可以了。每个点只会被扩展一次，于是扩展的复杂度是 $O(siz)$，总复杂度 $O(n\log n)$。   

代码：   

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,k,c[500003],num[500003],rt,sz[500003],F[500003],mx[500003],sumsz,mk[500003],ans,k1,k2,k3,k4,k5,k6,k7,k8,k9;
int stk[500003],tot,cs[500003];
vector<int>E[500003];
vector<int>lst[500003];
void get_rt(int now,int p){
	sz[now]=1;
	mx[now]=0;
	for(auto i:E[now]){
		if(i==p||mk[i])continue;
		get_rt(i,now);
		mx[now]=max(mx[now],sz[i]);
		sz[now]+=sz[i];
	}
	mx[now]=max(mx[now],sumsz-sz[now]);
	if(rt==-1||mx[now]<mx[rt])rt=now;
	return;
}
void dfs1(int now,int p){
	lst[c[now]].emplace_back(now);
	F[now]=p;
	for(auto i:E[now]){
		if(i==p||mk[i])continue;
		dfs1(i,now);
	}
	return;
}
void dfs2(int now,int p){
	lst[c[now]].clear();
	lst[c[now]].shrink_to_fit();
	sz[now]=1;
	for(auto i:E[now]){
		if(i==p||mk[i])continue;
		dfs2(i,now);
		sz[now]+=sz[i];
	}
	return;
}
void dfz(int now){
	lst[c[now]].emplace_back(now);
	mk[now]=1;
	for(auto i:E[now]){
		if(mk[i])continue;
		dfs1(i,now);
	}
	F[now]=0;
	stk[tot=1]=c[now];
	cs[c[now]]=1;
	for(int i=1;i<=tot;i++){
		for(auto j:lst[stk[i]]){
			k2=F[j];
			while(k2){
				if(cs[c[k2]]==1)break;
				stk[++tot]=c[k2];
				cs[c[k2]]=1;
				k2=F[k2];
			}
		}
	}
	for(int i=1;i<=tot;i++)cs[stk[i]]=0;
	for(int i=1;i<=tot;i++){
		if(num[stk[i]]!=lst[stk[i]].size())break;
		if(i==tot){
			ans=min(ans,tot);
		}
	}
	lst[c[now]].clear();
	lst[c[now]].shrink_to_fit();
	for(auto i:E[now]){
		if(mk[i])continue;
		dfs2(i,now);
	}
	for(auto i:E[now]){
		if(mk[i])continue;
		rt=-1;
		sumsz=sz[i];
		get_rt(i,0);
		dfz(rt);
	}
	return;
}
int main(){
	scanf("%d%d",&n,&k);
	ans=k;
	for(int i=1;i<n;i++){
		scanf("%d%d",&k1,&k2);
		E[k1].emplace_back(k2);
		E[k2].emplace_back(k1);
	}
	for(int i=1;i<=n;i++){
		scanf("%d",&c[i]);
		num[c[i]]++;
	}
	rt=-1;
	sumsz=n;
	get_rt(1,0);
	dfz(rt);
	printf("%d",ans-1);
	return 0;
}
```
