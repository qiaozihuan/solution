一个离线的时间 $\mathcal{O}(n \log n)$，空间 $\mathcal{O}(n)$ 的做法。

首先二元组可以看作染色，问题相当于求出一个点的颜色及其最后的有效修改时间。

考虑直接按 dfn 建线段树维护出区间（子树）信息。具体地，记录 $l,r,c$ 表示区间里最后一次染色为 $c$，最近一次非 $c$ 的染色是在时刻 $l-1$，最后一次 $c$ 的染色在时刻 $r$。

这样容易合并两个信息 $(l_1,r_1,c_1)$ 和 $(l_2,r_2,c_2)$（令 $r_1 < r_2$）：

+ 若 $c_1=c_2$，合并为 $(\max(l_1,l_2),r_2,c_2)$；
+ 若 $c_1\neq c_2$，合并为 $(\max(r_1+1,l_2),r_2,c_2)$。

用线段树维护，查询的时候得到子树 $x$ 的信息合并后的结果，其中的 $l-1$ 的值对应了最后一次有效修改的**前一次修改**的时间。

相当于要再查出区间内在它之后，最早的修改的编号。可以离线，按照修改时间扫描线，线段树维护即可。

```cpp
int n,m,p[1000005],dfn[1000005],sz[1000005],out[1000005],tim;
vector<int>E[1000005];

void dfs(int x){
	dfn[x]=(++tim);
	sz[x]=1;
	for(auto y: E[x])
		dfs(y),sz[x]+=sz[y];
	out[x]=tim;
}
struct Info{
	int l,r,id;
	Info(){ l=r=id=0; }
	Info(int L,int R,int ID){ l=L, r=R, id=ID; }
};
inline Info operator+ (Info A, Info B){
	if(A.r>B.r) swap(A,B);
	if(A.id != B.id) return Info(max(A.r+1,B.l), B.r, B.id);
	else return Info(max(A.l,B.l), B.r, B.id);
}
namespace ds{
	Info tr[4000005];
	inline void pushup(int pos){
		tr[pos]=tr[pos<<1]+tr[pos<<1|1];
	}
	void update(int l,int r,int x,Info w,int pos){
		if(l==r){
			tr[pos]=tr[pos]+w;
			return;
		}
		int mid=(l+r)>>1;
		if(x<=mid) update(l,mid,x,w,pos<<1);
		else update(mid+1,r,x,w,pos<<1|1);
		pushup(pos);
	}
	Info query(int l,int r,int ql,int qr,int pos){
		if(r<ql || qr<l) return Info();
		if(ql<=l && r<=qr) return tr[pos];
		int mid=(l+r)>>1; Info ans;
		if(ql<=mid) ans = ans + query(l,mid,ql,qr,pos<<1);
		if(mid<qr) ans = ans + query(mid+1,r,ql,qr,pos<<1|1);
		return ans;
	}
}
namespace sgt{
	int val[4000005];
	void pushup(int pos){
		val[pos] = min(val[pos<<1], val[pos<<1|1]);
	}
	void update(int l,int r,int x,int w,int pos){
		if(l==r) {
			val[pos] = min(val[pos], w);
			return;
		}		
		int mid=(l+r)>>1;
		if(x<=mid) update(l,mid,x,w,pos<<1);
		else update(mid+1,r,x,w,pos<<1|1);
		pushup(pos);
	}
	int query(int l,int r,int ql,int qr,int pos){
		if(r<ql || qr<l) return 0x3f3f3f;
		if(ql<=l && r<=qr) return val[pos];
		int mid=(l+r)>>1;
		return min(query(l,mid,ql,qr,pos<<1), query(mid+1,r,ql,qr,pos<<1|1));
	}
}
tuple<int,int,int>qry[1000005]; int _qry;
pair<int,int>upd[1000005]; int _upd;
int ans1[1000005], ans2[1000005], oans[1000005];

void procedure(){
	memset(sgt::val, 0x3f, sizeof(sgt::val));
	n=read(),m=read();
	for(int i=2;i<=n;i++) p[i]=read(), E[p[i]].pb(i);
	dfs(1);

	for(int z=1;z<=m;z++){
		int op=read(), x=read();
		if(op==1){
			int c=read();
			ds::update(1,n,dfn[x],Info(1,z,c),1);
			upd[++_upd] = {z,dfn[x]};
		}else{
			oans[z] = 1;
			auto [l,r,c] = ds::query(1,n,dfn[x],out[x],1);
			if(c){
				qry[++_qry] = {l,x,z};
				ans1[z] = c;
			}
		}
	}

	sort(qry+1, qry+_qry+1, greater<tuple<int,int,int>>());
	sort(upd+1, upd+_upd+1, greater<pair<int,int>>());

	int pt = 1;
	for(int i=1; i<=_qry; i++){
		auto [l,x,z] = qry[i];
		while(pt <= _upd && upd[pt].fi >= l) {
			auto [z,dfn] = upd[pt++];
			sgt::update(1,n,dfn,z,1);
		}
		ans2[z] = sgt::query(1,n,dfn[x],out[x],1);
	}
	for(int z=1;z<=m;z++)
		if(oans[z]) printf("%d %d\n", ans1[z], ans2[z]);
}
```
