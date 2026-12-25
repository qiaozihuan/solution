考虑对每个点找到两侧首个不小于他的，若没有或与其相等，则当前点删不了；否则，把他们之间的点删完之后，下一轮就删当前点。而他们之间的点，实际上只需要求区间 $\max$，单调栈处理即可。

考虑区间查询，你发现如果区间不包含两侧首个不小于他的点任一个，这个点就删不了，否则其贡献无变化。故而一个点贡献仅当左右端点与时间各满足一个条件，形如一个三维偏序，直接上 CDQ 即可。

```cpp
const int N=2e5+5;

int n,q;
int a[N];
int lb[N],rb[N],lm[N],tlm[N];
int stk[N],top;

int ans[N];
struct node{int id,l,r,t;}ns[N<<1];

int dat[N];
void modify(int x,int v){for(;x<=n;x+=x&-x)dat[x]+=v;}
int query(int x){int v=0;for(;x;x-=x&-x)v+=dat[x];return v;}

void solve(int lq,int rq){
	if(lq==rq)return;
	sort(ns+lq,ns+rq+1,[&](node a,node b){return a.r!=b.r?a.r<b.r:a.l!=b.l?a.l>b.l:a.t!=b.t?a.t<b.t:a.id<b.id;});
	int m=lq+rq>>1;solve(lq,m),solve(m+1,rq);
	sort(ns+lq,ns+m+1,[&](node a,node b){return a.l<b.l;});
	sort(ns+m+1,ns+rq+1,[&](node a,node b){return a.l<b.l;});
	int i,j;
	for(i=rq,j=m;i>m;--i){
		while(j>=lq&&ns[j].l>=ns[i].l)!ns[j].id&&(modify(ns[j].t,1),1),--j;
		if(ns[i].id)ans[ns[i].id]-=query(ns[i].t);
	}
	for(++j;j<=m;++j)if(!ns[j].id)modify(ns[j].t,-1);
}

void INIT(){}
void MAIN(){
	read(n,q);
	rep(i,1,n){
		read(a[i]);
		while(top&&a[stk[top]]<=a[i]){
			int x=stk[top--];
			rb[x]=i;
			if(a[x]<a[i])chmax(lm[x],tlm[x]),++lm[x];
			else lm[x]=lm[i]=inf;
			chmax(tlm[stk[top]],lm[x]);
		}
		if(!top)lm[i]=inf;
		else lb[i]=stk[top],lm[i]=tlm[stk[top]];
		stk[++top]=i;
	}
	while(top)lm[stk[top]]=inf,rb[stk[top]]=n+1,--top;
	rep(i,1,n)ns[i]={0,lb[i],rb[i],lm[i]};
	// rep(i,1,n)cerr<<lb[i]<<" "<<rb[i]<<" "<<lm[i]<<"\n";
	rep(i,1,q){int l,r,t;read(l,r,t);ns[n+i]={i,l,r,t};ans[i]=r-l+1;};
	solve(1,n+q);
	rep(i,1,q)put(ans[i]);
}
```
