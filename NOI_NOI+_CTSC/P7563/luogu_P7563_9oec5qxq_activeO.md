早上随到的题，调了一个下午还多，早上的题还没改，快调吐了。

## 题意

给你一个内向基环树森林，给定点的权值 $ a_i $ 和修改他的权值成任意数的代价 $ c_i $，你可以进行若干次修改，问最小代价使得每个点的权值都大于等于他指向的点。

## 思路

首先显然每棵基环树互不影响，我们计算每棵基环树的最小代价相加。

然后基环树的经典套路，把他看成每个环的节点上吊了一棵树，先处理树然后再处理环。

树上有个显然的 $ dp $，定义 $ f_{u,i} $ 表示 $ u $ 的权值修改为 $ i $，使他的子树满足条件的最小代价，有：

$$ f_{u,i} \leftarrow \sum_{v \in son(u)} \min_{j=i}^{m} f_{v,j} + [a_u \neq i]c_u $$

然后提前加上所有的 $ c_u $，进行一步转化：

$$ f_{u,i} \leftarrow \sum_{v \in son(u)} \min_{j=i}^{m} f_{v,j} - [a_u = i] c_u $$

然后离散化后，就可以用线段树优化了，观察到前面都是后缀查询，所以前面一部分就线段树合并维护，先处理后缀维护后缀的最小值即可，后面其实就是线段树的单点修改。

然后接着考虑环，环上的点显然权值要求都相等，所以我们可以枚举他等于环上哪些点的权值（或都不是），计算取最小即可。

## 细节

- 下传标记和线段树合并的时候一定要注意不能给 $ 0 $ 点修改了，不然之后 $ pushup $ 的时候会错。
- 每次计算一棵新的基环树时要清空。
- $ \text{define int long long} $ 会炸空间。
- 合并前清空后缀标记。
- 环有可能是自环也有可能是二元环，判环时要注意。

## 代码

```cpp
// Problem: P7563 [JOISC 2021 Day4] 最悪の記者 4 (Worst Reporter 4)
// Contest: Luogu
// URL: https://www.luogu.com.cn/problem/P7563
// Memory Limit: 500 MB
// Time Limit: 4000 ms

#include <bits/stdc++.h>

using namespace std;

typedef long long ll;

const int maxn=2e5+5;
struct edge{
	int to,nxt;
}e[maxn<<1];
int head[maxn],len,tot=0;
ll minu,minv;
struct Tree{
	ll tr[maxn*60],tag[maxn*60];
	int lc[maxn*60],rc[maxn*60];
	void pushup(int now){
		tr[now]=min(tr[lc[now]],tr[rc[now]]);
	}
	void pushdown(int now){
		if(!tag[now]) return;
		// if(!lc[now]) lc[now]=++tot;
		// if(!rc[now]) rc[now]=++tot;
		if(lc[now]){
			tag[lc[now]]+=tag[now];
			tr[lc[now]]+=tag[now];
		}
		if(rc[now]){
			tr[rc[now]]+=tag[now];
			tag[rc[now]]+=tag[now];
		}
		tag[now]=0;
	}
	int update(int now,int l,int r,int x,ll v){
		if(!now) now=++tot;
		if(l==r){
			tr[now]=v;
			return now;
		}
		pushdown(now);
		int mid=(l+r)>>1;
		if(x<=mid) lc[now]=update(lc[now],l,mid,x,v);
		else rc[now]=update(rc[now],mid+1,r,x,v);
		pushup(now);
		return now;
	}
	ll query(int now,int l,int r,int ql,int qr){
		if(!now) return 0;
		if(ql<=l&&qr>=r) return tr[now];
		int mid=(l+r)>>1;
		ll res=0;
		pushdown(now);
		if(ql<=mid) res=min(res,query(lc[now],l,mid,ql,qr));
		if(qr>mid) res=min(res,query(rc[now],mid+1,r,ql,qr));
		return res;
	}
	int merge(int u,int v,int l,int r){
		if(!u){
			minv=min(minv,tr[v]);
			if(v){
				tr[v]+=minu;
				tag[v]+=minu;
			}
			return v;
		}
		// printf("pp%d %lld %lld %lld %lld\n",u,v,r,minu,minv);
		if(!v){
			minu=min(minu,tr[u]);
			tr[u]+=minv;
			tag[u]+=minv;
			return u;
		}
		if(l==r){
			minu=min(minu,tr[u]);
			minv=min(minv,tr[v]);
			tr[u]=min(tr[u]+minv,tr[v]+minu);
			return u;
		}
		pushdown(u);
		pushdown(v);
		int mid=(l+r)>>1;
		rc[u]=merge(rc[u],rc[v],mid+1,r);
		lc[u]=merge(lc[u],lc[v],l,mid);
		pushup(u);
		return u;
	}
	// int merge2(int u,int v,int l,int r){
		// // printf("pq%d %d %d %d\n",u,v,l,r);
		// if(!u){
			// minv=min(minv,tr[v]);
			// tr[v]=minv;
			// return v;
		// }
		// if(!v) return u;
		// if(l==r){
			// minv=min(minv,tr[v]);
			// tr[u]+=minv;
			// return u;
		// }
		// pushdown(u);
		// pushdown(v);
		// int mid=(l+r)>>1;
		// rc[u]=merge2(rc[u],rc[v],mid+1,r);
		// lc[u]=merge2(lc[u],lc[v],l,mid);
		// pushup(u);
		// return u;
	// }
}tt;
int rt[maxn],n;
ll a[maxn],c[maxn],lsh[maxn],res=0;
int st[maxn],top=0,ph[maxn],cnt=0;
bool inst[maxn],flag=0,bk[maxn];
int llen=0,ss;
bool vis[maxn];

inline void init(){
	memset(head,-1,sizeof(head));
	len=1;
}
void add(int u,int v){
	e[++len].to=v;
	e[len].nxt=head[u];
	head[u]=len;
}

void dfs1(int u,int ff){
	st[++top]=u;
	inst[u]=1;
	for(int i=head[u];i!=-1;i=e[i].nxt){
		int v=e[i].to;
		if((i^1)==ff) continue;
		// printf("ll%d %lld\n",u,v);
		if(inst[v]){
			while(top&&st[top]!=v){
				bk[st[top]]=1;
				ph[++cnt]=st[top];
				top--;
			}
			top--;
			ph[++cnt]=v;
			bk[v]=1;
			flag=1;
			return;
		}
		dfs1(v,i);
		if(flag) return;
	}
	top--;
	inst[u]=0;
}

void dfs2(int u,int ff){
	vis[u]=1;
	for(int i=head[u];i!=-1;i=e[i].nxt){
		int v=e[i].to;
		if((i^1)==ff||bk[v]) continue;
		dfs2(v,i);
		minu=minv=0;
		rt[u]=tt.merge(rt[u],rt[v],1,llen);
		// printf("kk%lld %lld\n",u,v);
		// for(int i=1;i<=llen;i++){
			// printf("%lld %lld\n",i,tt.query(rt[u],1,llen,i,i));
		// }
	}
	if(u!=ss) rt[u]=tt.update(rt[u],1,llen,a[u],tt.query(rt[u],1,llen,a[u],llen)-c[u]);
	// printf("kk%lld\n",u);
	// for(int j=1;j<=llen;j++) printf("%lld ",tt.query(rt[u],1,llen,j,j));
	// puts("");
}

bool cmp(int x,int y){
	return a[x]<a[y];
}

signed main(){
	
	init();
	
	scanf("%d",&n);
	for(int i=1;i<=n;i++){
		int v;
		scanf("%d %lld %lld",&v,&a[i],&c[i]);
		add(i,v);
		// printf("%lld %lld\n",i,v);
		add(v,i);
		lsh[++llen]=a[i];
		res+=c[i];
	}
	
	// printf("kk%lld\n",res);
	
	sort(lsh+1,lsh+llen+1);
	llen=unique(lsh+1,lsh+llen+1)-lsh-1;
	for(int i=1;i<=n;i++) a[i]=lower_bound(lsh+1,lsh+llen+1,a[i])-lsh;
	
	// printf("kk%d\n",llen);
	// for(int i=1;i<=n;i++) printf("%lld %lld\n",i,a[i]);
	
	// printf("%lld\n",cnt);
	// for(int i=1;i<=cnt;i++) printf("kk%d\n",ph[i]);
	
	for(int i=1;i<=n;i++){
		if(vis[i]) continue;
		top=0;
		cnt=0;
		flag=0;
		dfs1(i,0);
		// printf("pp%lld\n",cnt);
		rt[0]=0;
		for(int j=1;j<=cnt;j++){
			ss=ph[j];
			dfs2(ph[j],0);
			// printf("kk%lld %lld %lld\n",ph[j],rt[ph[j]],tt.query(rt[ph[j]],1,llen,1,llen));
			minu=minv=0;
			rt[0]=tt.merge(rt[0],rt[ph[j]],1,llen);
		}
		// puts("here");
		// for(int j=1;j<=llen;j++) printf("%lld ",tt.query(rt[0],1,llen,j,j));
		sort(ph+1,ph+cnt+1,cmp);
		// for(int j=1;j<=cnt;j++) printf("%lld %lld\n",ph[j],a[ph[j]]);
		// puts("");
		ll ret=tt.query(rt[0],1,llen,1,llen),tmp=c[ph[1]];
		// printf("%lld\n",ret);
		for(int j=2;j<=cnt;j++){
			if(a[ph[j]]==a[ph[j-1]]) tmp+=c[ph[j]];
			else{
				ret=min(ret,tt.query(rt[0],1,llen,a[ph[j-1]],llen)-tmp);
				tmp=c[ph[j]];
			}
		}
		ret=min(ret,tt.query(rt[0],1,llen,a[ph[cnt]],llen)-tmp);
		// printf("here%lld : %lld %lld\n",rt[0],tt.query(rt[0],1,llen,1,llen),ret);
		res+=ret;
	}
	
	printf("%lld\n",res);
	
	return 0;
}
```
