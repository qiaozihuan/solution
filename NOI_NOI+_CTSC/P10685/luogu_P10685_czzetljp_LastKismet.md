考虑二分答案判定，应保证任意非终止时刻任意兔子能量非零。

考虑形式化上述要求，不妨将各物品拆成多个价值为 $1$ 的，那么一只兔子应当得到 $\max\{len-p_i,0\}$ 个物品，其得到的第 $j$ 个物品下标应当在 $[x_i,x_i+p_i+j-1]$ 内。

容易视作二分图匹配，是很经典的贪心匹配模型，每个物品与其右侧右端点最小的 $t$ 个区间匹配即可，容易证明不存在更优秀的匹配方案。容易扫描线权值线段树维护。

```cpp
const int N=1e5+5;

int n,m;ll V;
pii sa[N],sb[N];

int tot,rt;
ll dat[N*128],laz[N*128];
int tag[N*128],ls[N*128],rs[N*128];
il void push(int x,ll l,ll r){
	if(!ls[x])ls[x]=++tot,dat[ls[x]]=laz[ls[x]]=ls[ls[x]]=rs[ls[x]]=tag[ls[x]]=0;
	if(!rs[x])rs[x]=++tot,dat[rs[x]]=laz[rs[x]]=ls[rs[x]]=rs[rs[x]]=tag[rs[x]]=0;
	if(tag[x])dat[ls[x]]=laz[ls[x]]=dat[rs[x]]=laz[rs[x]]=0,tag[ls[x]]=tag[rs[x]]=1,tag[x]=0;
	if(laz[x]){
		ll m=l+r>>1;
		dat[ls[x]]+=laz[x]*(m-l+1),laz[ls[x]]+=laz[x];
		dat[rs[x]]+=laz[x]*(r-m),laz[rs[x]]+=laz[x];
		laz[x]=0;
	}
}
void modify(ll lq,ll rq,ll v,int &x=rt,ll l=0,ll r=V){
	if(!x)x=++tot,dat[x]=laz[x]=ls[x]=rs[x]=tag[x]=0;
	if(lq<=l&&r<=rq)return dat[x]+=v*(r-l+1),laz[x]+=v,void();
	ll m=l+r>>1;push(x,l,r);
	if(lq<=m)modify(lq,rq,v,ls[x],l,m);
	if(m<rq)modify(lq,rq,v,rs[x],m+1,r);
	dat[x]=dat[ls[x]]+dat[rs[x]];
}
ll query(ll lq,ll rq,int x=rt,ll l=0,ll r=V){
	if(lq>rq||!x)return 0;
	if(lq<=l&&r<=rq)return dat[x];
	ll m=l+r>>1;push(x,l,r);ll res=0;
	if(lq<=m)res+=query(lq,rq,ls[x],l,m);
	if(m<rq)res+=query(lq,rq,rs[x],m+1,r);
	return res;
}
void findel(ll v,int x=rt,ll l=0,ll r=V){
	if(!x||!v)return ;
	if(dat[x]<=v)return dat[x]=laz[x]=0,tag[x]=1,void();
	if(l==r)return dat[x]=max(0ll,dat[x]-v),void();
	ll m=l+r>>1;push(x,l,r);
	if(dat[ls[x]]>=v)findel(v,ls[x],l,m);
	else findel(v-dat[ls[x]],rs[x],m+1,r),dat[ls[x]]=laz[ls[x]]=0,tag[ls[x]]=1;
	dat[x]=dat[ls[x]]+dat[rs[x]];
}

bool check(ll len){
	tot=rt=0;int i,j;
	for(i=1,j=1;i<=m;++i){
		while(j<=n&&sa[j].fir<=sb[i].fir){
			ll ned=max(0ll,len-sa[j].sec);
			if(ned)modify(sa[j].fir+sa[j].sec,sa[j].fir+sa[j].sec+ned-1,1);
			++j;
		}
		if(query(0,sb[i].fir-1))return 0;
		findel(sb[i].sec);
	}
	if(dat[rt])return 0;
	while(j<=n)if(len-sa[j++].sec>0)return 0;
	return 1;
}

void INIT(){}
void MAIN(){
	read(n,m);
	ll sum=0;
	rep(i,1,n)read(sa[i].fir,sa[i].sec),sum+=sa[i].sec;
	rep(i,1,m)read(sb[i].fir,sb[i].sec),sum+=sb[i].sec;
	sort(sa+1,sa+1+n),sort(sb+1,sb+1+m);
	ll l=0,r=sum/n;V=sa[n].fir+r;
	while(l<r){
		ll md=l+r+1>>1;
		if(check(md))l=md;
		else r=md-1;
	}
	put(l);
}
```
