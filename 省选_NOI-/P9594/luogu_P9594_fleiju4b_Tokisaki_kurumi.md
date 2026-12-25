# [P9594](https://www.luogu.com.cn/problem/P9594)

思路：线段树优化 dp。根据经典思路设 $f_{i,c}$ 表示选到颜色为 $c$ 的右端点在 $i$ 的线段的最大权值和，不难列出转移式子：

$$
f_{r_{i},c_{i}}=\max(f_{r_i,c_i},\max_{j=1}^{r_i} f_{j,c_i}+w_i,\max_{j=1}^{l_i-1}\max_{k} f_{j,k}+w_i)
$$

前两个是好转移的，主要是最后面的一个该如何转移，我们发现我们的状态只有 $O(m)$ 个，所以最后面的式子有用的点也只有 $O(m)$ 个，所以我们考虑记录一下他在那个点被更新完，只有在这时在统计他造成的贡献。但通过看特殊性质发现还有一种情况我们更新不到，就是前面的区间包含了后面的区间，考虑对后面进行一个区间加即可，用动态开点线段树，点数不超过 $O(m\log m)$ 个，时间复杂度 $\mathcal{O}(m\log m)$。

### code

```cpp
int n,m;
int tot;
struct tree{
	int ls,rs;
	int maxx;
	int add;
}t[M<<1];
struct seg{
	int l,r,c,w;
	bool operator < (const seg &x) const {
		return l==x.l?r<x.r:l<x.l;
	}
}a[N];
vector<int> v[N]; 
int b[N<<1],c[N];
struct segtree{
	int rt;
	inline void pushup(int p){
		t[p].maxx=max(t[t[p].ls].maxx,t[t[p].rs].maxx);
	}
	inline void update(int p,int v){
		if(!p) return;
		t[p].maxx+=v;
		t[p].add+=v;
	}
	inline void pushdown(int p){
		if(!p) return;
		if(t[p].add){
			update(t[p].ls,t[p].add);
			update(t[p].rs,t[p].add);
			t[p].add=0;
		}
	}
	void modify(int &p,int l,int r,int pos,int val){
		if(!p) p=++tot;
		//cout<<p<<' '<<l<<' '<<r<<' '<<pos<<' '<<val<<endl;
		if(l==r){
			t[p].maxx=max(val,t[p].maxx);
			return;
		}
		pushdown(p);
		int mid=l+r>>1;
		if(pos<=mid) modify(t[p].ls,l,mid,pos,val);
		else modify(t[p].rs,mid+1,r,pos,val);
		pushup(p);
		//cout<<p<<' '<<l<<' '<<r<<' '<<t[p].maxx<<endl;
	}
	void change(int &p,int l,int r,int L,int R,int val){
		if(L>r) return; 	
		if(!p) return;
		if(L<=l&&R>=r){
			update(p,val);
			return;
		}	
		pushdown(p);
		int mid=l+r>>1;
		if(L<=mid) change(t[p].ls,l,mid,L,R,val);
		if(R>mid) change(t[p].rs,mid+1,r,L,R,val);
		pushup(p);
	}
	int query(int p,int l,int r,int L,int R){
		if(!p) return 0;
		//cout<<p<<' '<<t[p].ls<<' '<<t[p].rs<<' '<<l<<' '<<r<<' '<<L<<' '<<R<<' '<<t[p].maxx<<endl;
		if(L<=l&&R>=r){
			return t[p].maxx;
		}
		pushdown(p);
		int mid=l+r>>1;
		int res=0;
		if(L<=mid) res=max(res,query(t[p].ls,l,mid,L,R));
		if(R> mid) res=max(res,query(t[p].rs,mid+1,r,L,R));
		return res;
	}
}f[N];
inline void solve(){
	read(m);
	int cntb=0,cntc=0;
	for(int i=1;i<=m;++i){
		read(a[i].l,a[i].r,a[i].c,a[i].w);
		b[++cntb]=a[i].l,b[++cntb]=a[i].r;
		c[++cntc]=a[i].c;
	}
	sort(b+1,b+cntb+1);
	sort(c+1,c+cntc+1);
	cntb=unique(b+1,b+cntb+1)-b-1;
	cntc=unique(c+1,c+cntc+1)-c-1;
	for(int i=1;i<=m;++i){
		a[i].l=lower_bound(b+1,b+cntb+1,a[i].l)-b;
		a[i].r=lower_bound(b+1,b+cntb+1,a[i].r)-b;
		a[i].c=lower_bound(c+1,c+cntc+1,a[i].c)-c;
	}
	int maxx=0;
	int ans=0;
	int res;
	sort(a+1,a+m+1);
	for(int i=1,j=1;i<=m;++i){
		//cout<<"-------------------------------"<<endl;
		v[a[i].r].pb(a[i].c);
		for(;j<a[i].l;++j){
			for(auto c:v[j]){
				maxx=max(maxx,f[c].query(f[c].rt,1,cntb,1,a[i].l-1));
			}
		}
		res=max(maxx,f[a[i].c].query(f[a[i].c].rt,1,cntb,1,a[i].r))+a[i].w;
		//cout<<maxx<<' '<<res<<endl;
		f[a[i].c].modify(f[a[i].c].rt,1,cntb,a[i].r,res);
		f[a[i].c].change(f[a[i].c].rt,1,cntb,a[i].r+1,cntb,a[i].w);
		ans=max(ans,res);
		ans=max(ans,t[f[a[i].c].rt].maxx);
	}
	write(ans);
}

```
