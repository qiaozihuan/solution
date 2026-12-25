你考虑 E 必然会操作 $a_i+b_i$ 最大的 $k$ 个数。故而答案实际上就是选中的 $a$ 之和减去 $a+b$ 最大的 $k$ 个值。

不妨先按 $a+b$ 排序，然后钦定一个分界，在分界后选 $k$ 个 $b$ 最小的，然后把分界前所有 $a$ 都选上。对于一个 $k$，容易倒着扫描线维护优先队列。

现在要对所有 $k$ 计算答案，后缀信息容易主席树维护。你发现 $k$ 增大分界不右移，决策单调性直接分治即可。复杂度 $O(n\log^2n)$。

```cpp
const int N=2e5+5;

int n,q;
struct node{int a,b;}ns[N];
int xv[N],xc,ct[N];

int tot,rt[N];
int ls[N*20],rs[N*20],cnt[N*20];ll sum[N*20];
void modify(int k,int &x,int l=1,int r=xc){
	++tot,ls[tot]=ls[x],rs[tot]=rs[x],cnt[tot]=cnt[x],sum[tot]=sum[x],x=tot;
	if(l==r)return cnt[x]=1,sum[x]=xv[l],void();
	int m=l+r>>1;k<=m?modify(k,ls[x],l,m):modify(k,rs[x],m+1,r);
	cnt[x]=cnt[ls[x]]+cnt[rs[x]],sum[x]=sum[ls[x]]+sum[rs[x]];
}
ll query(int k,int x,int l=1,int r=xc){
	if(!k)return 0;
	if(cnt[x]==k)return sum[x];
	int m=l+r>>1;
	return cnt[ls[x]]>=k?query(k,ls[x],l,m):sum[ls[x]]+query(k-cnt[ls[x]],rs[x],m+1,r);
}

ll ans[N],sa[N];

void solve(int lq,int rq,int lb,int rb){
	int m=lq+rq>>1,mb=0;ll mv;
	rep(i,lb,min(rb,n-m+1)){
		ll v=sa[i-1]-query(m,rt[i]);
		if(!mb||mv<v)mb=i,mv=v;
	}
	ans[m]=mv;
	if(lq<m)solve(lq,m-1,mb,rb);
	if(m<rq)solve(m+1,rq,lb,mb);
}

void INIT(){}
void MAIN(){
	read(n,q);
	rep(i,1,n)read(ns[i].a,ns[i].b),xv[++xc]=ns[i].b;
	sort(ns+1,ns+1+n,[&](node a,node b){return a.a+a.b<b.a+b.b;});
	sort(xv+1,xv+1+xc);
	rep(i,1,n)ns[i].b=lower_bound(xv+1,xv+1+xc,ns[i].b)-xv,ns[i].b+=ct[ns[i].b]++;
	per(i,n,1)modify(ns[i].b,rt[i]=rt[i+1]);
	rep(i,1,n)sa[i]=sa[i-1]+ns[i].a;
	solve(0,n,1,n+1);
	rep(i,1,q){int k;read(k);put(ans[k]);}
}
```
