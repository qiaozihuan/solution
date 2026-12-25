### 前言
讲一个比较直观的做法。
### Solution
首先 $O(nq\log)$ 是简单的，直接用一个并查集维护联通块的合并，然后将边按照 $\min(a_u,a_v)$ 从大到小的顺序合并即可。

但是这样不方便更新每个子树的答案（主播在这里卡了好久），这时可以考虑从下往上更新。

设子树 $v$ 内有一个序列 $A_v$ 的点还没有合并，当前考虑到了点 $u$，设序列的最大值为 $mx$，若序列内的 $a_x\ge a_u$ 说明点 $x$ 只能在这里合并，且一定有一种方法将所有 $a_x\ge a_u$ 的点用 $mx-a_u$ 的代价合并掉，因为留下来的 $a_x\ge a_u$ 的点满足 $a_{fa_x}\ge a_x$，否则 $x$ 在 $fa_x$ 处就已经被合并。至于其它点就先保留，这样可以保证决策的最优性。

最后上传到 $rt$ 的时候再加上 $A_{rt}$ 的最大值减最小值即可，这个过程我们只关心每个序列的最大值和最小值，于是可以通过只有询问 2 的部分分。
```
void dfs(int u,int fa){
	mx[u]=mn[u]=a[u];
	for(int v:e[u]){
		if(v==fa) continue;
		dfs(v,u);
		ans[u]+=ans[v];
		if(mx[v]>a[u]) ans[u]+=mx[v]-a[u];
		mn[u]=min(mn[u],mn[v]);
	}
}
```
然后我们注意到序列 $A_u$ 的最大值只能是 $a_u$，且最小值是子树最小 $a_x$，于是子树内每条边 $(x,y)$ 的贡献是 $\max(0,a_y-a_x)$，子树内答案就变成：
$$
a_u-\min_{v\in sub_u} a_v+\sum \max(0,a_y-a_x)
$$
后者用 $n$ 棵动态开点线段树维护每个点连向儿子的边的 $\sum \max(0,a_y-a_x)$ 的权值和即可，每次修改只更新该节点和其父亲节点的权值和，于是 $O((n+q)\log n)$ 就做完了。

这里放上赛时写的非常丑陋的代码。
```
using namespace std;
struct node{
	int op,x,y;
}b[N];
vector<int >e[N]; 
ll a[N],w[N],tot=0;
ll n,q;

ll read(){
    ll x=0,f=1;char ch=getchar();
    while(ch<'0'||ch>'9'){if(ch=='-')f=-1;ch=getchar();}
    while(ch>='0'&&ch<='9'){x=x*10+ch-'0';ch=getchar();}
    return x*f;
}
ll mn[N<<2];
void change(int x,int l,int r,int u,ll v){
	if(l==r){
		mn[x]=v;
		return;
	}
	int mid=(l+r)>>1;
	if(u<=mid) change(lson,u,v);
	else change(rson,u,v);
	mn[x]=min(mn[ls],mn[rs]); 
}
ll qry(int x,int l,int r,int L,int R){
	if(L<=l && r<=R) return mn[x];
	ll p=1e18;
	int mid=(l+r)>>1;
	if(L<=mid) p=min(p,qry(lson,L,R));
	if(R>mid) p=min(p,qry(rson,L,R));
	return p; 
}
ll sum1[N<<2];
void change1(int x,int l,int r,int u,ll v){
	if(l==r){
		sum1[x]=v;
		return;
	}
	int mid=(l+r)>>1;
	if(u<=mid) change1(lson,u,v);
	else change1(rson,u,v);
	sum1[x]=sum1[ls]+sum1[rs];
}
ll qry1(int x,int l,int r,int L,int R){
	if(L<=l && r<=R) return sum1[x];
	ll p=0;
	int mid=(l+r)>>1;
	if(L<=mid) p+=qry1(lson,L,R);
	if(R>mid) p+=qry1(rson,L,R);
	return p; 
}
ll sum[N<<8];
int rt[N],lp[N<<8],rp[N<<8],cnt=0,f[N],dfn[N],sz[N],cnt1=0,num[N<<8];
int add(int x,int l,int r,int u,ll v){
	if(!x) x=++cnt;
	if(l==r){
		sum[x]+=w[u]*v;
		num[x]+=v;
		return x;
	}
	int mid=(l+r)>>1;
	if(u<=mid) lp[x]=add(lp[x],l,mid,u,v);
	else rp[x]=add(rp[x],mid+1,r,u,v);
	sum[x]=0,num[x]=0;
	if(lp[x]) sum[x]+=sum[lp[x]],num[x]+=num[lp[x]];
	if(rp[x]) sum[x]+=sum[rp[x]],num[x]+=num[rp[x]];
	return x; 
}
ll Qry(int x,int l,int r,int L,int R,int op){
	if(!x) return 0;
	if(L<=l && r<=R) return (op?sum[x]:num[x]);
	int mid=(l+r)>>1;
	ll p=0;
	if(L<=mid) p+=Qry(lp[x],l,mid,L,R,op);
	if(R>mid) p+=Qry(rp[x],mid+1,r,L,R,op);
	return p; 
}
void dfs(int u,int fa){
	f[u]=fa;
	dfn[u]=++cnt1;
	sz[u]=1;
	change(1,1,n,dfn[u],w[a[u]]);
	if(f[u]) rt[f[u]]=add(rt[f[u]],1,tot,a[u],1);
	for(int v:e[u]){
		if(v==fa) continue;
		dfs(v,u);
		sz[u]+=sz[v];
	}
	ll now=Qry(rt[u],1,tot,a[u],tot,1)-Qry(rt[u],1,tot,a[u],tot,0)*w[a[u]];
	change1(1,1,n,dfn[u],now);
}

int main()
{
    //freopen("player.in","r",stdin);
    //freopen("player.out","w",stdout);
    n=read();
    For(i,1,n) a[i]=w[++tot]=read();
    For(i,2,n){
    	int u=read();
    	e[u].pb(i);
    }
    q=read();
    For(i,1,q){
    	b[i].op=read();
    	if(b[i].op==1){
    		b[i].x=read(),b[i].y=w[++tot]=read();
    	}else{
    		b[i].x=read();
    	}
    }
    sort(w+1,w+tot+1);
    tot=unique(w+1,w+tot+1)-w-1;
    For(i,1,n) a[i]=lower_bound(w+1,w+tot+1,a[i])-w;
    For(i,1,q){
    	if(b[i].op==1) b[i].y=lower_bound(w+1,w+tot+1,b[i].y)-w;
    }
    dfs(1,0);
    For(i,1,q){
    	if(b[i].op==2){
    		int x=b[i].x;
    		cout<<w[a[x]]-qry(1,1,n,dfn[x],dfn[x]+sz[x]-1)+qry1(1,1,n,dfn[x],dfn[x]+sz[x]-1)<<endl;
    	}else{
    		int x=b[i].x,y=b[i].y;
    		ll now=Qry(rt[x],1,tot,y,tot,1)-Qry(rt[x],1,tot,y,tot,0)*w[y];
			change1(1,1,n,dfn[x],now);
			change(1,1,n,dfn[x],w[y]);
			if(!f[x]){
				a[x]=y;
				continue;
			}
			rt[f[x]]=add(rt[f[x]],1,tot,a[x],-1);
			rt[f[x]]=add(rt[f[x]],1,tot,y,1);
			now=Qry(rt[f[x]],1,tot,a[f[x]],tot,1)-Qry(rt[f[x]],1,tot,a[f[x]],tot,0)*w[a[f[x]]];
			change1(1,1,n,dfn[f[x]],now);
			a[x]=y;
    	}
    }
    return 0;
} 
```
