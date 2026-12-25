爱卡常做法。

首先进行拆点，这样原题转化为给定一颗每个点有 $0$ 或 $1$ 点权的带边权树，在这棵树上找到一个长度不超过 $w$ 的路径，最大化路径上的点权和。

考虑朴素的点分治，对于每个分治重心统计经过这个点的路径。先对于每个点求出它到重心的边权和与点权和，然后我们需要找到两个来自不同子树且边权和小于 $w$ 的点使得它们的点权和最大。将所有点按照边权和排序做一个对撞双指针，枚举后面的点并分别记录前缀点权最大值与其所在子树之外的点权最大值即可。

排序使用基数排序即可做到总复杂度 $O(n\log n)$，但一般实现仍然无法通过。使用 CSR 存图，并按 dfs 序重标号做到连续访问，再加上一些其他卡常技巧即可通过，最慢点 880ms。[测评链接](https://www.luogu.com.cn/record/309582477)。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long

static char ibuf[1<<22],*ip=ibuf,*ie=ibuf;
static inline char gc(){
	if(ip==ie){ie=(ip=ibuf)+fread(ibuf,1,1<<22,stdin);if(ip==ie)return 0;}
	return *ip++;
}
int read(){
	int s=0,f=1;
	char c=gc();
	while(c<'0'||c>'9'){
		if(c=='-')f=-1;
		c=gc();
	}
	while(c>='0'&&c<='9'){
		s=s*10+c-'0';
		c=gc();
	}
	return s*f;
}
const int N=1250005;
const int inf=1e18;

int n,lim;
int tot;

int32_t eu[N],ev[N],st[N+2],to[N<<1],deg_[N],cur_[N];
int ew[N];
int wt[N<<1];
int cnte;

struct node{
	int d,ks;
}a[N],tmpa[N];
int b1[N],b2[N];
int cnt16[65536];
int ans;

int32_t stk[N];
int32_t val[N],fa[N],siz[N],mx[N],dnum[N];
char dang[N],vis[N];
int dep[N];

void radix(int m){
	if(m<=1)return;
	if(m<8192){
		sort(a,a+m,[](const node&x,const node&y){return x.d<y.d;});
		return;
	}
	int mxv=0;
	for(int i=0;i<m;i++)mxv=max(mxv,a[i].d);
	int ps=1;
	while(ps<4&&(mxv>>(16*ps)))ps++;
	node *s=a,*t=tmpa;
	for(int p=0;p<ps;p++){
		int sh=16*p;
		memset(cnt16,0,sizeof(cnt16));
		for(int i=0;i<m;i++)++cnt16[(s[i].d>>sh)&65535];
		int sum=0;
		for(int i=0;i<65536;i++){int tp=cnt16[i];cnt16[i]=sum;sum+=tp;}
		for(int i=0;i<m;i++)t[cnt16[(s[i].d>>sh)&65535]++]=s[i];
		swap(s,t);
	}
	if(s!=a)memcpy(a,s,sizeof(node)*m);
}

int findrt(int s){
	int t=0;
	stk[t++]=s;fa[s]=0;
	for(int i=0;i<t;i++){
		int u=stk[i];
		for(int j=st[u];j<st[u+1];j++){
			int v=to[j];
			if(vis[v]||v==fa[u])continue;
			fa[v]=u;stk[t++]=v;
		}
	}
	for(int i=0;i<t;i++){int u=stk[i];siz[u]=1;mx[u]=0;dnum[u]=dang[u];}
	for(int i=t-1;i>0;i--){
		int u=stk[i],p=fa[u];
		siz[p]+=siz[u];
		dnum[p]+=dnum[u];
		if(siz[u]>mx[p])mx[p]=siz[u];
	}
	int t1=stk[0],t2=inf;
	for(int i=0;i<t;i++){
		int u=stk[i],cur=max((int)mx[u],t-siz[u]);
		if(cur<t2)t2=cur,t1=u;
	}
	return t1;
}

void cl(int c){
	int m=0;
	val[c]=dang[c];
	for(int i=st[c];i<st[c+1];i++){
		int v=to[i];
		if(vis[v]||wt[i]>lim)continue;
		dep[v]=wt[i];
		val[v]=val[c]+dang[v];
		fa[v]=c;
		int tp=0;stk[tp++]=v;
		if(dang[v]){a[m].d=dep[v];a[m].ks=((int)val[v]<<32)|i;m++;}
		while(tp){
			int u=stk[--tp];
			for(int j=st[u];j<st[u+1];j++){
				int v2=to[j];
				if(vis[v2]||v2==fa[u])continue;
				dep[v2]=dep[u]+wt[j];
				if(dep[v2]>lim)continue;
				val[v2]=val[u]+dang[v2];
				fa[v2]=u;
				if(dang[v2]){a[m].d=dep[v2];a[m].ks=((int)val[v2]<<32)|i;m++;}
				stk[tp++]=v2;
			}
		}
	}
	if(!m)return;
	radix(m);

	b1[0]=a[0].ks;b2[0]=-1;
	for(int i=1;i<m;i++){
		int v1=b1[i-1]>>32,s1=b1[i-1]&0xffffffff;
		int v2=0,s2=0;
		if(b2[i-1]>=0){v2=b2[i-1]>>32;s2=b2[i-1]&0xffffffff;}
		int k=a[i].ks>>32,s=a[i].ks&0xffffffff;
		if(s==s1){
			if(k>v1)v1=k;
		}else if(k>v1){
			v2=v1;s2=s1;v1=k;s1=s;
		}else if(s==s2){
			if(k>v2)v2=k;
		}else if(k>v2){
			v2=k;s2=s;
		}
		b1[i]=(v1<<32)|s1;
		b2[i]=(v2>0)?((v2<<32)|s2):(-1);
	}

	int dc=dang[c];
	for(int i=0;i<m;i++)if((a[i].ks>>32)>ans)ans=a[i].ks>>32;
	int j=m-1;
	for(int i=0;i<m;i++){
		while(j>=0&&a[i].d+a[j].d>lim)--j;
		int hi=min(j,i-1);
		if(hi<0)continue;
		int v1=b1[hi]>>32,s1=b1[hi]&0xffffffff,k;
		if(s1!=(a[i].ks&0xffffffff))k=v1;
		else if(b2[hi]>=0)k=b2[hi]>>32;
		else continue;
		int cand=(a[i].ks>>32)+k-dc;
		if(cand>ans)ans=cand;
	}
}

void slv(int s,int dn){
	if(dn<=ans)return;
	int c=findrt(s);
	cl(c);vis[c]=1;
	int sum=dnum[s];
	for(int i=st[c];i<st[c+1];i++){
		int v=to[i];
		if(vis[v])continue;
		if(v==fa[c])slv(v,sum-dnum[c]);
		else slv(v,dnum[v]);
	}
}

int solve(){
	n=read(),lim=read();
	tot=n;
	for(int i=1;i<n;i++){
		int p=read(),l=read(),c=read();
		int ld=0;
		for(int j=1;j<=c;j++){
			int d=read();
			++tot;dang[tot]=1;
			if(j==1){eu[cnte]=p;ev[cnte]=tot;ew[cnte]=d;}
			else{eu[cnte]=tot-1;ev[cnte]=tot;ew[cnte]=d-ld;}
			cnte++;ld=d;
		}
		if(c==0){eu[cnte]=p;ev[cnte]=i+1;ew[cnte]=l;cnte++;}
		else{eu[cnte]=tot;ev[cnte]=i+1;ew[cnte]=l-ld;cnte++;}
	}
	for(int e=0;e<cnte;e++){++deg_[eu[e]];++deg_[ev[e]];}
	int acc=0;
	for(int u=1;u<=tot;u++){st[u]=acc;cur_[u]=acc;acc+=deg_[u];}
	st[tot+1]=acc;
	for(int e=0;e<cnte;e++){
		int x=eu[e],y=ev[e];
		to[cur_[x]]=y;wt[cur_[x]++]=ew[e];
		to[cur_[y]]=x;wt[cur_[y]++]=ew[e];
	}
	int r=0;
	stk[r++]=1;fa[1]=0;
	for(int i=0;i<r;i++){
		int u=stk[i];
		for(int j=st[u];j<st[u+1];j++){
			int v=to[j];
			if(v==fa[u])continue;
			fa[v]=u;stk[r++]=v;
		}
	}
	for(int i=0;i<r;i++)siz[stk[i]]=i+1;
	for(int i=0;i<cnte;i++){eu[i]=siz[eu[i]];ev[i]=siz[ev[i]];}
	for(int i=1;i<=tot;i++)mx[siz[i]]=dang[i];
	for(int i=1;i<=tot;i++)dang[i]=(char)mx[i];
	for(int u=1;u<=tot;u++)deg_[u]=0;
	for(int e=0;e<cnte;e++){++deg_[eu[e]];++deg_[ev[e]];}
	acc=0;
	for(int u=1;u<=tot;u++){st[u]=acc;cur_[u]=acc;acc+=deg_[u];}
	st[tot+1]=acc;
	for(int e=0;e<cnte;e++){
		int x=eu[e],y=ev[e];
		to[cur_[x]]=y;wt[cur_[x]++]=ew[e];
		to[cur_[y]]=x;wt[cur_[y]++]=ew[e];
	}
	ans=(tot>n)?1:0;
	slv(1,tot-n);
	return ans;
}

signed main(){
//	freopen("road.in","r",stdin);
//	freopen("road.out","w",stdout);
	printf("%lld\n",solve());
	return 0;
}
```
