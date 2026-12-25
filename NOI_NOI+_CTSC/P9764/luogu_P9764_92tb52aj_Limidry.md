校内模拟赛题目，赛事想到了建图但是不会求欧拉回路也不会 m=1。

以下定义相邻的节点间的距离为 $d$。

容易发现当有一个 $m\neq1$ 时，$d$ 可以直接确定。不妨先来做这个情况。令第 $i$ 根绳子第一个节点到绳子首端为 $l_i$，最后一个节点到绳子尾端的距离为 $r_i$。则第 $i$ 根绳子后面接着第 $j$ 根绳子需要 $r_i+l_j=d$，即 $l_j=d-r_i$。

考虑建图，以长度作为点编号。对于长度 $u$，有所有满足 $l_i=u$ 的点，向 $d-r_i$ 建边。这样可以得到一个图。发现最终的方案应当满足在图上走，经过每条边恰好一次。因为一条边恰好就是对应着两根绳子的相接，而一共只有 $n$ 条边，感性理解以下得到就是每条边都要经过一次，即求图上的欧拉路，经过一个点时将一个这个点所含有的绳子加进答案即可。

考虑 $m=1$ 的情况，有一个很符合直觉的东西是你要去选一个最长的结尾配一个最短的开头。但是这两个东西都有可能是被单独飞到两端的，此时就是次长的结尾或者次短的开头甚至两者一起。考虑枚举这四种情况，直接按照这个算 d 然后和上面同样的方法验证即可。

个人认为代码有难度，并且写的很乱，不建议参考。

::::info[code]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=100005;
int n;
struct rope{
	int m,s,p,lp;
}r[N];
vector<pair<int,int> >e[N<<1];
int eid[N<<1];
int in[N<<1],out[N<<1];
int s[N<<1];
int vis[N<<1]; 
int ans[N<<1];int cnt=0;
void dfs(int u){
//	printf("   @@@@  %d %d\n",u,e[u].size());
	for(;eid[u]<out[u];eid[u]++){
		int v=e[u][eid[u]].first,id=e[u][eid[u]].second;
		if(!vis[id]){
			vis[id]=1;
			dfs(v);
			ans[++cnt]=id;
		}
	}
}
bool check(int d){
	int m=0;
	for(int i=1;i<=n;i++)
		s[++m]=r[i].p,s[++m]=d-r[i].lp;
	sort(s+1,s+m+1);
	int len=unique(s+1,s+m+1)-(s+1);
	for(int i=1;i<=n;i++){
		int x=lower_bound(s+1,s+len+1,r[i].p)-s,y=lower_bound(s+1,s+len+1,d-r[i].lp)-s;
		e[x].push_back(make_pair(y,i));
//		printf("%d:%d->%d   x:%d y:%d\n",i,x,y,r[i].p,d-r[i].lp);
		out[x]++,in[y]++;
	}
//	for(int i=1;i<=m;i++)
//		for(int j:ve[i])
//			printf("  %d %d\n",i,j);
	int cntj=0,cnto=0,st=lower_bound(s+1,s+len+1,1)-s,fg=0;
	for(int i=1;i<=m;i++){
		if(abs(in[i]-out[i])>1)fg=1;
		if(in[i]-out[i]==1)cntj++;
		if(in[i]-out[i]==-1)cnto++,st=i;
	}
//	printf("   %d %d\n",cntj,cnto);
	if(fg||(cntj!=cnto)||(cntj!=0&&cnto!=0&&cntj!=1&&cnto!=1)){
		cnt=0;
		for(int i=1;i<=m;i++)
			s[i]=0,out[i]=0,in[i]=0,vis[i]=0,ans[i]=0,eid[i]=0,e[i].clear();
		return 0;
	}
//	printf("@@%d\n",st);
	dfs(st);
	if(cnt==n){
		printf("Yes\n");
		reverse(ans+1,ans+cnt+1);
		for(int i=1;i<=cnt;i++)
			printf("%d ",ans[i]);
		return 1;
	}
	cnt=0;
	for(int i=1;i<=m;i++)
		s[i]=0,out[i]=0,in[i]=0,vis[i]=0,ans[i]=0,eid[i]=0,e[i].clear();
	return 0;
}
int d;
int a[N],b[N];
bool cmp(int ma,int mi){return ma>mi;}
int main(){
//	freopen("rope.in","r",stdin);
//	freopen("rope.out","w",stdout);
	scanf("%d",&n);
	bool flag1=0,flag2=0;
	for(int i=1;i<=n;i++){
		scanf("%d%d%d",&r[i].m,&r[i].s,&r[i].p);
		if(r[i].m!=1)flag1=1;
		int lasp=0;
		lasp=r[i].p;
		for(int j=2;j<=r[i].m;j++){
			int x;
			scanf("%d",&x);
			if(!d)d=x-lasp;
			if(x-lasp!=d)flag2=1;
			lasp=x;
		}
		r[i].lp=r[i].s-lasp;
	}
	if(flag2){
		printf("No");
		return 0;
	}
	if(flag1){
		int m=0;
		for(int i=1;i<=n;i++)
			s[++m]=r[i].p,s[++m]=d-r[i].lp;
		sort(s+1,s+m+1);
		int len=unique(s+1,s+m+1)-(s+1);
		for(int i=1;i<=n;i++){
			int x=lower_bound(s+1,s+len+1,r[i].p)-s,y=lower_bound(s+1,s+len+1,d-r[i].lp)-s;
			e[x].push_back(make_pair(y,i));
//			printf("%d:%d->%d   x:%d y:%d\n",i,x,y,r[i].p,d-r[i].lp);
			out[x]++,in[y]++;
		}
//		for(int i=1;i<=m;i++)
//			for(int j:ve[i])
//				printf("  %d %d\n",i,j);
		int cntj=0,cnto=0,st=lower_bound(s+1,s+len+1,1)-s,fg=0;
		for(int i=1;i<=m;i++){
			if(abs(in[i]-out[i])>1)fg=1;
			if(in[i]-out[i]==1)cntj++;
			if(in[i]-out[i]==-1)cnto++,st=i;
		}
//		printf("   %d %d\n",cntj,cnto);
		if(fg||(cntj!=cnto)||(cntj!=0&&cnto!=0&&cntj!=1&&cnto!=1)){
			printf("No");
			return 0;
		}
//		printf("@@%d\n",st);
		dfs(st);
		if(cnt==n){
			printf("Yes\n");
			reverse(ans+1,ans+cnt+1);
			for(int i=1;i<=cnt;i++)
				printf("%d ",ans[i]);
		}
		else printf("No");
	}
	else{
		for(int i=1;i<=n;i++)
			a[i]=r[i].p,b[i]=r[i].lp;
		sort(a+1,a+n+1,cmp);sort(b+1,b+n+1);
		if(!check(a[1]+b[1]))
			if(!check(a[1]+b[2]))
				if(!check(a[2]+b[1]))
					if(!check(a[2]+b[2]))
						printf("No");
	}
	return 0;
}

```
::::
