模拟赛出了这题的加强版，把 $k$ 的范围也设为了 $10^5$，正解复杂度为 $O(n\log^2(n))$ 记录一手。

首先考虑对于每个左端点 $l$ 维护满足条件的最小的 $r$，记为 $R_l$，一次修改操作就相当于是先删除这个点上的数，再插入一个数。

发现删除一个数是好维护的，记要删除的位置是 $x$，上一个和下一个与 $x$ 数相同的位置分别是 $pl,pr$，那么就相当于 $R_i \leftarrow \max(R_i,r) (l<i\leq x)$。

而插入一个数不好维护了，所以考虑不插入了，刚开始把所有的数都先插进去，然后线段树分治去进行删除，即对于第 $i$ 次修改 $(p,x)$，对应到 $[i,n]$ 删除 $a_p$，$[1,i)$ 删除 $x$。

求 $pl,pr$ 可以用 multiset 维护，然后可以用主席树维护 $R$ 序列做到撤销删除操作，撤销时把这个点多开的节点回收。

而对于答案的维护，可以发现 $R_i$ 显然是非严格递增的，所以如果我们维护线段树每个区间的答案，然后删除时对一个区间取 $\max$ 的操作其实就相当于二分到第一个大于 $r$ 的位置 $pos$，区间推平 $[1,pos]\cap[l+1,x]$，这部分修改区间的答案是容易得到的（就是取右端点时最短），然后在线段树上更新答案。

这实际实现上也可以用栈维护线段树节点的值的变化用于撤销，和写主席树本质上是一样的。


```cpp
// Problem: P7230 [COCI2015-2016#3] NEKAMELEONI
// Contest: Luogu
// URL: https://www.luogu.com.cn/problem/P7230
// Memory Limit: 488 MB
// Time Limit: 3000 ms

#include <bits/stdc++.h>

using namespace std;

typedef pair<int,int> pii;

const int inf=0x3f3f3f3f;
const int maxn=1e5+5;
int a[maxn],b[maxn];
multiset<int> st[maxn];
int tr[maxn<<6],lc[maxn<<6],rc[maxn<<6];
int tag[maxn<<6],res[maxn<<6],cnt=0;
vector<pii> vec[maxn<<2];
vector<int> vc[maxn];
int rt[maxn],tot=1;
int rb[maxn<<6][6],top=0;
bool bk[maxn];

void rec(int now){
	rb[++top][0]=now;
	rb[top][1]=tr[now];
	rb[top][2]=lc[now];
	rb[top][3]=rc[now];
	rb[top][4]=tag[now];
	rb[top][5]=res[now];
}
void pushup(int now){
	tr[now]=max(tr[lc[now]],tr[rc[now]]);
	res[now]=inf;
	if(lc[now]) res[now]=min(res[now],res[lc[now]]);
	if(rc[now]) res[now]=min(res[now],res[rc[now]]);
}
void pushdown(int now,int l,int r){
	if(!tag[now]) return;
	// printf("kk%d %d\n",lc[now],rc[now]);
	int mid=(l+r)>>1;
	rec(now);
	rec(lc[now]);
	rec(rc[now]);
	tr[lc[now]]=tag[lc[now]]=tag[now];
	res[lc[now]]=(tag[now]-mid+1);
	tr[rc[now]]=tag[rc[now]]=tag[now];
	res[rc[now]]=(tag[now]-r+1);
	tag[now]=0;
}
int update1(int now,int l,int r,int ql,int qr,int v){
	if(ql>qr) return 0;
	if(!now) now=++cnt;
	// printf("%d %d %d %d %d\n",now,l,r,tr[now],res[now]);
	rec(now);
	if(ql<=l&&qr>=r){
		tr[now]=tag[now]=v;
		res[now]=(v-r+1);
		return now;
	}
	pushdown(now,l,r);
	int mid=(l+r)>>1;
	if(ql<=mid) lc[now]=update1(lc[now],l,mid,ql,qr,v);
	if(qr>mid) rc[now]=update1(rc[now],mid+1,r,ql,qr,v);
	pushup(now);
	return now;
}
int update2(int now,int l,int r,int x,int v){
	if(!now) now=++cnt;
	// printf("%d %d %d %d %d\n",now,l,r,x,v);
	if(l==r){
		tr[now]=v;
		res[now]=v-l+1;
		return now;
	}
	int mid=(l+r)>>1;
	if(x<=mid) lc[now]=update2(lc[now],l,mid,x,v);
	else rc[now]=update2(rc[now],mid+1,r,x,v);
	pushup(now);
	return now;
}
int query(int now,int l,int r,int x){
	if(l==r) return l;
	int mid=(l+r)>>1;
	pushdown(now,l,r);
	if(tr[lc[now]]<x) return query(rc[now],mid+1,r,x);
	else return query(lc[now],l,mid,x);
}
int query2(int now,int l,int r,int x){
	if(!now) return 0;
	if(l==r) return tr[now];
	int mid=(l+r)>>1;
	pushdown(now,l,r);
	if(x<=mid) return query2(lc[now],l,mid,x);
	else return query2(rc[now],mid+1,r,x);
}

void update3(int now,int l,int r,int ql,int qr,pii x){
	if(ql>qr) return;
	if(ql<=l&&qr>=r){
		vec[now].push_back(x);
		return;
	}
	int mid=(l+r)>>1;
	if(ql<=mid) update3(now<<1,l,mid,ql,qr,x);
	if(qr>mid) update3(now<<1|1,mid+1,r,ql,qr,x);
}

int n,m,q;

void dfs(int now,int l,int r){
	int lst=tot,lst2=top;
	int tt=tot+1;
	tot++;
	rt[tt]=rt[lst];
	// printf("%d %d %d : %d %d\n",now,l,r,lst2,rt[tt]);
	for(int j=0;j<(int)vec[now].size();j++){
		pii x=vec[now][j];
		// printf("%d %d %d : %d %d\n",now,l,r,x.first,x.second);
		st[x.second].erase(st[x.second].find(x.first));
		auto ttt=st[x.second].lower_bound(x.first);
		if(ttt==st[x.second].end()){
			int ll=*(--ttt);
			// printf("here %d\n",ll);
			rt[tt]=update1(rt[tt],1,n,ll+1,n,inf);
			continue;
		}
		int rr=*(ttt),ll=*(--ttt);
		// printf("here %d %d\n",ll,rr);
		int tmp=query(rt[tt],1,n,rr)-1;
		if(tmp>ll) rt[tt]=update1(rt[tt],1,n,ll+1,min(x.first,tmp),rr);
	}
	// printf("kk%d %d %d\n",now,l,r);
	// for(int i=1;i<=n;i++) printf("%d ",query2(rt[tt],1,n,i));
	// puts("");
	if(l==r){
		if(bk[l]){
			if(res[rt[tt]]<=n) printf("%d\n",res[rt[tt]]);
			else puts("-1");
		}
		for(pii x : vec[now]) st[x.second].insert(x.first);
		tot=lst;
		while(top>lst2){
			int x=rb[top][0];
			tr[x]=rb[top][1];
			lc[x]=rb[top][2];
			rc[x]=rb[top][3];
			tag[x]=rb[top][4];
			res[x]=rb[top][5];
			top--;
		}
		// printf("%d %d back%d\n",l,r,lst2);
		return;
	}
	int mid=(l+r)>>1;
	dfs(now<<1,l,mid);
	dfs(now<<1|1,mid+1,r);
	for(pii x : vec[now]) st[x.second].insert(x.first);
	tot=lst;
	while(top>lst2){
		int x=rb[top][0];
		tr[x]=rb[top][1];
		lc[x]=rb[top][2];
		rc[x]=rb[top][3];
		tag[x]=rb[top][4];
		res[x]=rb[top][5];
		top--;
	}
	// printf("%d %d back%d\n",l,r,lst2);
}

int num[maxn];

int main(){
	
	// freopen("mex.in","r",stdin);
	// freopen("mex.out","w",stdout);
	
	scanf("%d %d %d",&n,&m,&q);
	for(int i=1;i<=m;i++) st[i].insert(0);
	for(int i=1;i<=n;i++){
		scanf("%d",&a[i]);
		st[a[i]].insert(i);
		b[i]=a[i];
		vc[i].push_back(a[i]);
	}
	for(int i=1;i<=q;i++){
		int op,x,y;
		scanf("%d",&op);
		if(op==1){
			scanf("%d %d",&x,&y);
			update3(1,1,q,1,i-1,make_pair(x,y));
			update3(1,1,q,i,q,make_pair(x,b[x]));
			b[x]=y;
			st[y].insert(x);
			vc[x].push_back(y);
		}else bk[i]=1;
	}
	
	int now=0,j=0;
	for(int i=1;i<=n;i++){
		while(j<n&&now<m){
			j++;
			for(int x : vc[j]){
				if(!num[x]) now++;
				num[x]++;
			}
		}
		// printf("%d : %d %d\n",i,j,now);
		if(now==m) rt[1]=update2(rt[1],1,n,i,j);
		else rt[1]=update2(rt[1],1,n,i,inf);
		for(int x : vc[i]){
			num[x]--;
			if(!num[x]) now--;
		}
	}
	
	// for(int i=1;i<=n;i++) printf("%d ",query2(rt[1],1,n,i));
	// puts("kk");
	
	// printf("kk%d %d\n",tr[rt[1]],res[rt[1]]);
	
	dfs(1,1,q);
	
	return 0;
}
```
