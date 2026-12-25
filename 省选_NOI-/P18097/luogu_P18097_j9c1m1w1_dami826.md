首先 $A,B$ 是不重要的，重要的只有两者异或后的结果。

看到区间异或，考虑差分，将区间异或转成两个定点上的异或。

我们称 $A,B$ 异或后再差分的结果上为 $1$ 的位置为关键位，给出的能够进行的两个定点上的异或为二元组，那么两个关键位能够同时被异或，当且仅当两者能被若干个二元组首尾相接中间项互相抵消拼出来。

此时把位看成点，二元组看成边，直接建图，那么一张图是合法的当且仅当它的每个连通块中的关键点（关键位对应的点）数量均为偶数，这是易于维护的，使用并查集即可。

有一个特殊情况，就是 $r=n$ 时会涉及到 $n+1$ 这个点。由于 $n+1$ 这个点不在讨论范围内，所以它最后反转不反转都可以，也就是只要包含它的连通块一定合法，特判一下就可以。

但是还要回答缺每一条边时的情况，考虑缺一分治，也就是在线段树上 dfs 时进到一个儿子的子树里时就加入另一个子树里的边，出来时删除这些边，删除使用可撤销并查集，可以在 $O(m \log m)$ 次合并和撤销操作下经过每一个缺一条边的状态，由于并查集无法使用路径压缩，复杂度 $O(m \log m \log n+n)$，可以通过。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int t,n,m,s[200010],fa[200010],siz[200010],val[200010],l[200010],r[200010],flag[200010],cnt;
struct node{
	int id,v,sz,f,ff;
};
vector<node> op;
int find(int x){
	if(fa[x]==x){
		return x;
	}
	return find(fa[x]);
}
void merge(int x,int y){
	x=find(x);
	y=find(y);
	if(x==y){
		return;
	}
	if(siz[x]<siz[y]){
		swap(x,y);
	}
	op.emplace_back((node){y,val[y],siz[y],flag[y],flag[x]});
	cnt-=flag[y]+flag[x];
	siz[x]+=siz[y];
	val[x]+=val[y];
	fa[y]=x;
	if(find(n+1)!=x){
		cnt+=(flag[x]=(val[x]&1));
	}
	else{
		flag[x]=0;
	}
}
void roll(){
	node p=op.back();
	op.pop_back();
	cnt+=p.f+p.ff-flag[fa[p.id]];
	val[fa[p.id]]-=p.v;
	siz[fa[p.id]]-=p.sz;
	flag[fa[p.id]]=p.ff;
	val[p.id]=p.v;
	siz[p.id]=p.sz;
	flag[p.id]=p.f;
	fa[p.id]=p.id;
}
void solve(int nl,int nr){
	if(nl==nr){
		printf("%d",cnt==0);
		return;
	}
	int psz=op.size();
	int mid=(nl+nr)>>1;
	for(int i=mid+1;i<=nr;i++){
		merge(l[i],r[i]);
	}
	solve(nl,mid);
	while(op.size()>psz){
		roll();
	}
	for(int i=nl;i<=mid;i++){
		merge(l[i],r[i]);
	}
	solve(mid+1,nr);
	while(op.size()>psz){
		roll();
	}
}
signed main(){
	scanf("%lld",&t);
	while(t--){
		cnt=0;
		scanf("%lld %lld",&n,&m);
		for(int i=1;i<=n;i++){
			scanf("%1lld",&s[i]);
		}
		for(int i=1;i<=n;i++){
			int tmp;
			scanf("%1lld",&tmp);
			s[i]^=tmp;
		}
		for(int i=1;i<=m;i++){
			scanf("%lld %lld",&l[i],&r[i]);
			r[i]++;
		}
		for(int j=1;j<=n;j++){
			val[j]=s[j]^s[j-1];
		}
		val[n+1]=0;
		for(int j=1;j<=n+1;j++){
			fa[j]=j;
			siz[j]=1;
			if(j==n+1){
				flag[j]=0;
			}
			else{
				cnt+=(flag[j]=val[j]);
			}
		}
		solve(1,m);
		printf("\n");
	}
	return 0;
}
```
