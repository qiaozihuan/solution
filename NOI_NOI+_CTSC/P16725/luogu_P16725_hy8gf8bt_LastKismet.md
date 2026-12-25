注意到之前元素集合一定时元素贡献一定，考虑倒序选区间。注意力惊人到每次贪心地选放当前位置贡献最大的区间即可，容易调整法证明，此顺序下贡献不增而交换后换过来的更小值会成为新的瓶颈。

考虑实现，不妨对每个点维护区间覆盖数，那么需要对每个区间维护区间内覆盖数为 $1$ 的点数，注意到每个点只会变为 $1$ 至多一次，因此考虑线段树维护区间 $\min$ 出现 $1$ 的时候暴力递归下去更新即可，对每个点找唯一覆盖区间是容易的，每个区间的贡献放外面用一个优先队列处理一下，注意此算法需要特殊处理线段树上的 $0$。

```cpp
const int N=6e4+5;

int n,q;
struct node{int l,r;}ns[N];
int xc,xv[N];

namespace s2{
    set<pii> st[N];pii dat[N<<2];
    void build(int x=1,int l=1,int r=xc){
        if(l==r)return st[l].clear(),dat[x]={0,0},void();
        int m=l+r>>1;build(x<<1,l,m),build(x<<1|1,m+1,r);
        dat[x]={0,0};
    }
    void ins(int k,pii v,int x=1,int l=1,int r=xc){
        if(l==r)return st[l].insert(v),dat[x]=*st[l].rbegin(),void();
        int m=l+r>>1;k<=m?ins(k,v,x<<1,l,m):ins(k,v,x<<1|1,m+1,r);
        dat[x]=max(dat[x<<1],dat[x<<1|1]);
    }
    void del(int k,pii v,int x=1,int l=1,int r=xc){
        if(l==r)return st[l].erase(v),dat[x]=st[l].size()?*st[l].rbegin():pii{0,0},void();
        int m=l+r>>1;k<=m?del(k,v,x<<1,l,m):del(k,v,x<<1|1,m+1,r);
        dat[x]=max(dat[x<<1],dat[x<<1|1]);
    }
    pii query(int lq,int rq,int x=1,int l=1,int r=xc){
        if(lq<=l&&r<=rq)return dat[x];
        int m=l+r>>1;
        if(rq<=m)return query(lq,rq,x<<1,l,m);
        if(m<lq)return query(lq,rq,x<<1|1,m+1,r);
        return max(query(lq,rq,x<<1,l,m),query(lq,rq,x<<1|1,m+1,r));
    }
}

int val[N],vis[N];
grheap<pii> pq;
il void md(int x,int v){val[x]+=v,pq.push(val[x],x);}

namespace s1{
    struct node{int v,c;}ns[N<<2];int laz[N<<2];
    il node merge(node a,node b){
        if(a.v>b.v)swap(a,b);
        if(a.v==b.v)a.c+=b.c;
        return a;
    }
    void build(int x=1,int l=1,int r=xc){
        laz[x]=0;
        if(l==r)return ns[x]={0,xv[l+1]-xv[l]},void();
        int m=l+r>>1;build(x<<1,l,m),build(x<<1|1,m+1,r);
        ns[x]=merge(ns[x<<1],ns[x<<1|1]);
    }
    il void push(int x){
        ns[x<<1].v+=laz[x],ns[x<<1|1].v+=laz[x];
        laz[x<<1]+=laz[x],laz[x<<1|1]+=laz[x];
        laz[x]=0;
    }
    void budify(int lq,int rq,int v,int x=1,int l=1,int r=xc){
        if(lq<=l&&r<=rq)return ns[x].v+=v,laz[x]+=v,void();
        int m=l+r>>1;push(x);
        if(lq<=m)budify(lq,rq,v,x<<1,l,m);
        if(m<rq)budify(lq,rq,v,x<<1|1,m+1,r);
        ns[x]=merge(ns[x<<1],ns[x<<1|1]);
    }
	void modify0(int x,int l,int r){
		if(l==r)return ns[x].v=inf,void();
		int m=l+r>>1;push(x);
		if(!ns[x<<1].v)modify0(x<<1,l,m);
		if(!ns[x<<1|1].v)modify0(x<<1|1,m+1,r);
		ns[x]=merge(ns[x<<1],ns[x<<1|1]);
	}
	void modify1(int x,int l,int r){
		if(l==r)return md(s2::query(1,l).sec,ns[x].c);
		int m=l+r>>1;push(x);
		if(ns[x<<1].v==1)modify1(x<<1,l,m);
		if(ns[x<<1|1].v==1)modify1(x<<1|1,m+1,r);
		ns[x]=merge(ns[x<<1],ns[x<<1|1]);
	}
    void modify(int lq,int rq,int v,int x=1,int l=1,int r=xc){
        int m=l+r>>1;
        if(lq<=l&&r<=rq){
            ns[x].v+=v,laz[x]+=v;
            if(!ns[x].v){
				if(l==r)return ns[x].v=inf,void();
                push(x);
                if(!ns[x<<1].v)modify0(x<<1,l,m);
                if(!ns[x<<1|1].v)modify0(x<<1|1,m+1,r);
                ns[x]=merge(ns[x<<1],ns[x<<1|1]);
            }
            if(ns[x].v==1){
				if(l==r)return md(s2::query(1,l).sec,ns[x].c);
                push(x);
                if(ns[x<<1].v==1)modify1(x<<1,l,m);
                if(ns[x<<1|1].v==1)modify1(x<<1|1,m+1,r);
                ns[x]=merge(ns[x<<1],ns[x<<1|1]);
            }
        }else{
            push(x);
            if(lq<=m)modify(lq,rq,v,x<<1,l,m);
            if(m<rq)modify(lq,rq,v,x<<1|1,m+1,r);
            ns[x]=merge(ns[x<<1],ns[x<<1|1]);
        }
    }
}

void INIT(){}
void MAIN(int T){
	read(n,q);xc=0;
    rep(i,1,q)read(ns[i].l,ns[i].r),xv[++xc]=ns[i].l,xv[++xc]=ns[i].r+1;
    sort(xv+1,xv+xc+1),xc=unique(xv+1,xv+xc+1)-xv-1;
    rep(i,1,q)ns[i].l=lower_bound(xv+1,xv+xc+1,ns[i].l)-xv,ns[i].r=upper_bound(xv+1,xv+xc+1,ns[i].r)-xv-1;
    --xc;
    rep(i,1,q)val[i]=vis[i]=0;
    s2::build();rep(i,1,q)s2::ins(ns[i].l,{ns[i].r,i});
    s1::build();rep(i,1,q)s1::budify(ns[i].l,ns[i].r,1);s1::modify(1,xc,0);
    rep(i,1,q)if(!val[i])pq.push(val[i],i);
    int ans=inf;
    while(pq.size()){
        auto [v,x]=pq.top();pq.pop();
        if(v!=val[x]||vis[x])continue;
        chmin(ans,v);vis[x]=1;
        s2::del(ns[x].l,{ns[x].r,x});
        s1::modify(ns[x].l,ns[x].r,-1);
    }put(ans);
}
```
