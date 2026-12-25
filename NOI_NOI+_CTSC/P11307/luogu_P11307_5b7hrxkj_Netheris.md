蓝莓板子题。

原题要求最小生成树的边权之和，考虑 Boruvka 算法。

题目给的是点连向区间的无向边，这里我们分讨一下。

先考虑边是点连向区间的，枚举连通块，用线段树维护最小值。

然后考虑区间连向点，用另一个线段树，每次区间修改，在一个节点维护不同连通块的最大、次大值，如果当前节点和最大值所在的连通块相等，就用次大值即可，反之用最大值。

时间复杂度为 $O(n\log^2n)$。


```cpp
#include<bits/stdc++.h>
#define fir first
#define sec second
using namespace std;
inline int read(){
	int x=0;bool f=0;char ch=getchar();
	while(ch<'0'||ch>'9')f^=(ch=='-'),ch=getchar();
	while('0'<=ch&&ch<='9')x=(x<<1)+(x<<3)+(ch^48),ch=getchar();
	return f?-x:x;
}
const int Maxn=1e5+5,inf=2e6;
int n,m;
int a[Maxn];
pair<int,int>t[Maxn<<2];
void build(int x,int l,int r){
	t[x]={inf,-1};if(l==r)return;
	int mid=l+r>>1;
	build(x<<1,l,mid);build(x<<1|1,mid+1,r);
}
void change(int x,int l,int r,int d){
	if(l==r)return void(t[x]={a[d],d});
	int mid=l+r>>1;
	if(mid>=d)change(x<<1,l,mid,d);
	else change(x<<1|1,mid+1,r,d);
	t[x]=min(t[x<<1],t[x<<1|1]);
}
pair<int,int>query(int x,int l,int r,int L,int R){
	if(L<=l&&r<=R)return t[x];
	int mid=l+r>>1;
	if(mid>=L&&mid<R)return min(query(x<<1,l,mid,L,R),query(x<<1|1,mid+1,r,L,R));
	if(mid>=L)return query(x<<1,l,mid,L,R);
	return query(x<<1|1,mid+1,r,L,R);
}
pair<int,int>wh[Maxn];
vector<int>g[Maxn];
int f[Maxn];
int find(int x){return f[x]==x?x:f[x]=find(f[x]);}
struct node{int l,r;};
vector<node>e[Maxn];
struct tree{
	struct Tree{
		pair<int,int>val1,val2;
	}t[Maxn<<2],tmpppp;
	void build(int x,int l,int r){
		t[x].val1=t[x].val2={inf,-1};
		if(l==r)return;
		int mid=l+r>>1;
		build(x<<1,l,mid);build(x<<1|1,mid+1,r);
	}
	void change(int x,int l,int r,int L,int R,pair<int,int>p){
		if(L<=l&&r<=R){
			if(p<t[x].val1){
				if(p.sec!=t[x].val1.sec)t[x].val2=t[x].val1;
				t[x].val1=p;
			}else if(p<t[x].val2&&p.sec!=t[x].val1.sec)t[x].val2=p;
			return;
		}
		int mid=l+r>>1;
		if(mid>=L)change(x<<1,l,mid,L,R,p);
		if(mid<R)change(x<<1|1,mid+1,r,L,R,p);
	}
	void dfs(int x,int l,int r,Tree res){
		if(t[x].val1<res.val1){
			if(t[x].val1.sec!=res.val1.sec)res.val2=res.val1;
			res.val1=t[x].val1;
		}else if(t[x].val1<res.val2&&t[x].val1.sec!=res.val1.sec)res.val2=t[x].val1;
		if(t[x].val2<res.val2&&t[x].val2.sec!=res.val1.sec)res.val2=t[x].val2;
		if(l==r){
			pair<int,int>tmp;
			if(find(l)==res.val1.sec)tmp=res.val2;
			else tmp=res.val1;
			tmp.fir+=a[l];wh[find(l)]=min(wh[find(l)],tmp);
			return;
		}
		int mid=l+r>>1;
		dfs(x<<1,l,mid,res);dfs(x<<1|1,mid+1,r,res);
	}
}A;
signed main(){
//	freopen(".in","r",stdin);
//	freopen(".out","w",stdout);
	n=read();m=read();
	for(int i=1;i<=n;i++)a[i]=read();
	for(int i=1;i<=n;i++)f[i]=i;
	for(int i=1;i<=m;i++){
		int x=read(),l=read(),r=read();
		e[x].push_back({l,r});
	}
	int kuai=n-1;long long ans=0;
	while(kuai){
		A.build(1,1,n);
		for(int i=1;i<=n;i++)g[i].clear(),wh[i]={inf,-1};
		for(int i=1;i<=n;i++)g[find(i)].push_back(i);
		build(1,1,n);
		for(int i=1;i<=n;i++){
			if(find(i)==i){
				for(int k:g[i]){
					for(node j:e[k]){
						pair<int,int>tmp=query(1,1,n,j.l,j.r);
						tmp.fir+=a[k];
						wh[i]=min(wh[i],tmp);
						tmp.sec=i;tmp.fir=a[k];
						A.change(1,1,n,j.l,j.r,tmp);
					}
				}
				for(int j:g[i])change(1,1,n,j);
			}
		}
		build(1,1,n);
		for(int i=n;i;i--){
			if(find(i)==i){
				for(int k:g[i]){
					for(node j:e[k]){
						pair<int,int>tmp=query(1,1,n,j.l,j.r);
						tmp.fir+=a[k];
						wh[i]=min(wh[i],tmp);
					}
				}
				for(int j:g[i])change(1,1,n,j);
			}
		}
		A.tmpppp.val1=A.tmpppp.val2={inf,-1};
		A.dfs(1,1,n,A.tmpppp);
		for(int i=1;i<=n;i++){
//			printf("%d ",find(i));
			if(wh[i].fir<inf&&find(wh[i].sec)!=find(i)){
				ans+=wh[i].fir;
				f[find(wh[i].sec)]=find(i);
				kuai--;
			}
		}//puts("");
	}printf("%lld\n",ans);
	return 0;
}

```
