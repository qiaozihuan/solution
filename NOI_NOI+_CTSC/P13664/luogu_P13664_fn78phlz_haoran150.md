树套树做法。

分析性质：至少要对所有行或所有列进行一次操作，但是如果行的操作中混入了列，那么答案只会变小不会变大。因此只有两种可能，要么全部都取行，要么全部都取列。

行列对称，因此只取一边进行分析。考虑我们需要完成什么，若干行相同区间的 $\text{mex}$ 最小值。

先解决 $\text{mex}$ 的问题。解决离线静态区间 $\text{mex}$ 的经典做法有分块、莫队、普通线段树、值域线段树，等等。

由于我们需要若干行相同区间的 $\text{mex}$，因此我们是需要每个位置的 $\text{mex}$ 都在的，所以我们选择普通线段树。

普通线段树的维护方法：维护一个辅助数组 $nxt_i$ 表示下一个值与 $i$ 上的值相同的位置。则左右端点在区间 $(i,nxt_i)$ 的询问的最大值不大于 $a_i$，线段树上就维护区间取 $\min$（注意这里推荐采用标记永久化的写法）。那么区间 $[l,r]$ 的 $\text{mex}$ 就是更新完前 $l-1$ 个区间 $\min$ 时线段树的 $r$ 的值。

显然我们不能对于每一行都这么建一颗线段树，最外面再建一个线段树维护连续若干行的内部线段树。

将矩阵翻一下，两者取 $\max$ 即可。

:::success[code]
```cpp
int n,m,q,innervn;
#define inf 1e9
vector<vector<int>> a,b,nxt;
int nxtp[N],ot[N];
#define mid ((l+r)>>1)
int innercnt = 0;
struct InnerSegment{
	int lson,rson,val;
}tr[N<<7];
struct Req{
	int x1,y1,x2,y2;
}r[N];
struct Liner{
	int x1,x2,y,id;
};
vector<Liner> rr[N];
void innerupdate(int &x,int l,int r,int ql,int qr,int v){
	if(ql>qr||l>qr||r<ql) return ;
	if(!x){
		x = ++innercnt;
		tr[x].lson = tr[x].rson = 0;
		tr[x].val = inf;
	}
	if(ql<=l&&r<=qr){
		tr[x].val = min(tr[x].val,v);
		return ;
	}
	innerupdate(tr[x].lson,l,mid,ql,qr,v);
	innerupdate(tr[x].rson,mid+1,r,ql,qr,v);
	//注意已经标记永久化了 
//	tr[x].val = min(tr[x].lson?tr[tr[x].lson].val:inf,tr[x].rson?tr[tr[x].rson].val:inf);
	return ;
}
int innerquery(int x,int l,int r,int q){
	if(!x) return inf;
	if(l==r) return tr[x].val;
	if(q<=mid)return min(tr[x].val,innerquery(tr[x].lson,l,mid,q));
	else return min(tr[x].val,innerquery(tr[x].rson,mid+1,r,q));
}
int root[N<<2];
void outerupdate(int x,int l,int r,int outq,int inql,int inqr,int v){
	innerupdate(root[x],1,innervn,inql,inqr,v);
	if(l==r) return ;
	if(outq<=mid) outerupdate((x<<1),l,mid,outq,inql,inqr,v);
	else outerupdate((x<<1|1),mid+1,r,outq,inql,inqr,v);
	return ;
}
int outerquery(int x,int l,int r,int outql,int outqr,int inq){
	if(l>outqr||r<outql) return inf;
	if(outql<=l&&r<=outqr) return innerquery(root[x],1,innervn,inq);
	return min(outerquery(x<<1,l,mid,outql,outqr,inq),outerquery(x<<1|1,mid+1,r,outql,outqr,inq));
}
signed main(){
	read(n,m,q);
	a.resize(n+5);
	b.resize(m+5);
	innervn = m;
	for(int i=1;i<=m;++i) b[i].resize(n+5),b[i][0] = 0;
	for(int i=1;i<=n;++i){
		a[i].resize(m+5);
		a[i][0] = 0;
		for(int j=1;j<=m;++j){
			read(a[i][j]);
			b[j][i] = a[i][j];
		}
	}
	for(int i=1;i<=q;++i) read(r[i].x1,r[i].y1,r[i].x2,r[i].y2),ot[i] = 0;
	
	nxt.resize(n+5);
	for(int i=1;i<=n;++i){
		for(int j=0;j<m+1;++j) nxtp[j] = m+1;
		nxt[i].resize(m+5);
		for(int j=m;j;--j){
			if(a[i][j]>=m+1){
				nxt[i][j] = j;
				continue;
			}
			nxt[i][j] = nxtp[a[i][j]];
			nxtp[a[i][j]] = j;
		}
		for(int j=0;j<m+1;++j){
			if(nxtp[j]>1) outerupdate(1,1,n,i,1,nxtp[j]-1,j);
		}
	}
	for(int i=1;i<=m;++i) rr[i].clear();
	for(int i=1;i<=q;++i) rr[r[i].y1].push_back({r[i].x1,r[i].x2,r[i].y2,i});
	for(int i=1;i<=m;++i){
		for(Liner node:rr[i]){
			ot[node.id] = max(ot[node.id],outerquery(1,1,n,node.x1,node.x2,node.y));
		}
		for(int j=1;j<=n;++j){
			if(nxt[j][i]-1>=i+1){
				outerupdate(1,1,n,j,i+1,nxt[j][i]-1,a[j][i]);
			}
		}
	}
	
	swap(n,m);
	vector<vector<int>>().swap(nxt);
	for(int i=1;i<=q;++i) swap(r[i].x1,r[i].y1),swap(r[i].x2,r[i].y2);
	memset(root,0,sizeof root);
	innercnt = 0;
	innervn = m;
	
	nxt.resize(n+5);
	for(int i=1;i<=n;++i){
		for(int j=0;j<m+1;++j) nxtp[j] = m+1;
		nxt[i].resize(m+5);
		for(int j=m;j;--j){
			if(b[i][j]>=m+1){
				nxt[i][j] = j;
				continue;
			}
			nxt[i][j] = nxtp[b[i][j]];
			nxtp[b[i][j]] = j;
		}
		for(int j=0;j<m+1;++j){
			if(nxtp[j]>1)outerupdate(1,1,n,i,1,nxtp[j]-1,j);
		}
	}
	for(int i=1;i<=m;++i) rr[i].clear();
	for(int i=1;i<=q;++i) rr[r[i].y1].push_back({r[i].x1,r[i].x2,r[i].y2,i});
	for(int i=1;i<=m;++i){
		for(Liner node:rr[i]){
			ot[node.id] = max(ot[node.id],outerquery(1,1,n,node.x1,node.x2,node.y));
		}
		for(int j=1;j<=n;++j){
			if(nxt[j][i]-1>=i+1) outerupdate(1,1,n,j,i+1,nxt[j][i]-1,b[j][i]);
		}
	}
	for(int i=1;i<=q;++i) write(ot[i],'\n');
    return 0;
}
```
:::
