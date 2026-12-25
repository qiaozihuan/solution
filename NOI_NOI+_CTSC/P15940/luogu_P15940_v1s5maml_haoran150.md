简要题意：对于一个初始全为0的矩阵，有 $n$ 次矩形范围加 $k$ 操作（$k\ge 1$），每次操作后询问包含所有大于等于 $X$ 的格子的最小矩形大小。

注意到，对于所有矩阵的格子上，值的大小都是单调不减的，也就是说，禁区是越变越大的。但是我们刚开始并不知道第一个禁区格子的发源地，于是考虑时光倒流。

那么禁区的边界是越缩越小的，因此四个方向的处理方法都是相同的，我们以左边界为例。

接下来我们需要双指针+扫描线。一个指针从左往右扫边界，另一个指针表示当前边界下有哪些天以前不是禁区。

于是这里除了扫描线的正常加删矩形外，还有一些由于被排除而删除的矩形。也就是说，我们目前刻画的状态就是第 $cur2$ 天，第 $cur1$ 列刚好不是它的禁区。换句话说，所有 $>cur2$ 天的禁区左边界都 $\le cur1$。

维护方法：我们扫描线每推进一条线，除了基础的线段加减，还要判断当前线段的最大值是否大于 $X$。如果大于 $X$，说明当前的时间下禁区边界就在这里，向更早的时间走，并且将当前时间的矩形贡献删去。因此我们需要一个维护区间最值，支持区间加减的数据结构，线段树。具体过程详见代码。

:::success[code]
```cpp
#define N 400005
#define int long long
int h,w,n,X,ot1[N],ot2[N],ot3[N],ot4[N];
struct Req{
	int tim,u,d,l,r,c;
}r[N];
struct Option{
	int tim,x,l,r,v;
};
vector<Option> opt;
vector<int> deq1,deq2;
namespace ST{
	#define lc(x) (x<<1)
	#define rc(x) (x<<1|1)
	#define mid ((l+r)>>1)
	struct Segment_Tree{
		int val,tag;
	}tr[N<<2];
	void pushdown(int x){
		if(tr[x].tag){
			if(lc(x)) tr[lc(x)].val += tr[x].tag,tr[lc(x)].tag += tr[x].tag;
			if(rc(x)) tr[rc(x)].val += tr[x].tag,tr[rc(x)].tag += tr[x].tag;
			tr[x].tag = 0;
		}
		return ;
	}
	void build(int x,int l,int r){
		tr[x].val = tr[x].tag = 0;
		if(l==r) return ;
		build(lc(x),l,mid);
		build(rc(x),mid+1,r);
		return ;
	}
	void add(int x,int l,int r,int ql,int qr,int val){
		if(ql>r||qr<l) return ;
		if(ql<=l&&r<=qr){
			tr[x].val += val;
			tr[x].tag += val;
			return ;
		}
		pushdown(x);
		add(lc(x),l,mid,ql,qr,val);
		add(rc(x),mid+1,r,ql,qr,val);
		tr[x].val = max(tr[lc(x)].val,tr[rc(x)].val);
		return ;
	}
	int query(int x,int l,int r,int ql,int qr){
		if(ql>r||qr<l) return 0;
		if(ql<=l&&r<=qr) return tr[x].val;
		pushdown(x);
		return max(query(lc(x),l,mid,ql,qr),query(rc(x),mid+1,r,ql,qr)); 
	}
	#undef mid
	#undef lc
	#undef rc
}

signed main(){
	read(h,w,n,X);
	for(int i=1;i<=n;++i){
		read(r[i].u,r[i].d,r[i].l,r[i].r,r[i].c);
		r[i].tim = i;
	}
	for(int i=1;i<=n;++i){
		deq1.emplace_back(r[i].u);
		deq1.emplace_back(r[i].d);
		deq2.emplace_back(r[i].l);
		deq2.emplace_back(r[i].r+1);
	}//有两个方向都要离散化 
	sort(deq1.begin(),deq1.end());
	deq1.erase(unique(deq1.begin(),deq1.end()),deq1.end());
	sort(deq2.begin(),deq2.end());
	deq2.erase(unique(deq2.begin(),deq2.end()),deq2.end());
	for(int i=1;i<=n;++i){
		opt.push_back({r[i].tim,lower_bound(deq2.begin(),deq2.end(),r[i].l)-deq2.begin()+1,lower_bound(deq1.begin(),deq1.end(),r[i].u)-deq1.begin()+1,lower_bound(deq1.begin(),deq1.end(),r[i].d)-deq1.begin()+1,r[i].c});
		opt.push_back({r[i].tim,lower_bound(deq2.begin(),deq2.end(),r[i].r+1)-deq2.begin()+1,lower_bound(deq1.begin(),deq1.end(),r[i].u)-deq1.begin()+1,lower_bound(deq1.begin(),deq1.end(),r[i].d)-deq1.begin()+1,-r[i].c});
	}//扫描线添加线段 
	sort(opt.begin(),opt.end(),[&](Option x,Option y){
		return x.x<y.x;
	});
	ST::build(1,1,deq1.size());
	int cur = n,opcnt = 0;
	for(int i=1;i<=deq2.size();++i){
		while(opcnt<opt.size()&&opt[opcnt].x==i){
			if(opt[opcnt].tim<=cur)ST::add(1,1,deq1.size(),opt[opcnt].l,opt[opcnt].r,opt[opcnt].v);
			++opcnt;
		}//扫描线操作 
		while(cur&&ST::query(1,1,deq1.size(),1,deq1.size())>=X){
			ot1[cur] = deq2[i-1];
			if(deq2[i-1]>=r[cur].l&&deq2[i-1]<=r[cur].r) ST::add(1,1,deq1.size(),lower_bound(deq1.begin(),deq1.end(),r[cur].u)-deq1.begin()+1,lower_bound(deq1.begin(),deq1.end(),r[cur].d)-deq1.begin()+1,-r[cur].c);//如果当前时间的贡献在线段树中，提前将它减去，并且将来在扫描线中就不管它了 
			--cur;
		}
	}
	deq1.clear(),deq2.clear(),opt.clear();
	
	for(int i=1;i<=n;++i){
		deq1.emplace_back(r[i].u);
		deq1.emplace_back(r[i].d);
		deq2.emplace_back(r[i].l-1);
		deq2.emplace_back(r[i].r);
	}
	sort(deq1.begin(),deq1.end());
	deq1.erase(unique(deq1.begin(),deq1.end()),deq1.end());
	sort(deq2.begin(),deq2.end());
	deq2.erase(unique(deq2.begin(),deq2.end()),deq2.end());
	for(int i=1;i<=n;++i){
		opt.push_back({r[i].tim,lower_bound(deq2.begin(),deq2.end(),r[i].l-1)-deq2.begin()+1,lower_bound(deq1.begin(),deq1.end(),r[i].u)-deq1.begin()+1,lower_bound(deq1.begin(),deq1.end(),r[i].d)-deq1.begin()+1,-r[i].c});
		opt.push_back({r[i].tim,lower_bound(deq2.begin(),deq2.end(),r[i].r)-deq2.begin()+1,lower_bound(deq1.begin(),deq1.end(),r[i].u)-deq1.begin()+1,lower_bound(deq1.begin(),deq1.end(),r[i].d)-deq1.begin()+1,r[i].c});
	}
	sort(opt.begin(),opt.end(),[&](Option x,Option y){
		return x.x>y.x;
	});
	ST::build(1,1,deq1.size());
	cur = n,opcnt = 0;
	for(int i=deq2.size();i;--i){
		while(opcnt<opt.size()&&opt[opcnt].x==i){
			if(opt[opcnt].tim<=cur){
				ST::add(1,1,deq1.size(),opt[opcnt].l,opt[opcnt].r,opt[opcnt].v);
			}
			++opcnt;
		}
		while(cur&&ST::query(1,1,deq1.size(),1,deq1.size())>=X){
			ot2[cur] = deq2[i-1];
			if(deq2[i-1]>=r[cur].l&&deq2[i-1]<=r[cur].r){
				ST::add(1,1,deq1.size(),lower_bound(deq1.begin(),deq1.end(),r[cur].u)-deq1.begin()+1,lower_bound(deq1.begin(),deq1.end(),r[cur].d)-deq1.begin()+1,-r[cur].c);
			}
			--cur;
		}
	}
	deq1.clear(),deq2.clear(),opt.clear();

	for(int i=1;i<=n;++i){
		swap(r[i].u,r[i].l);
		swap(r[i].d,r[i].r);
	}

	for(int i=1;i<=n;++i){
		deq1.emplace_back(r[i].u);
		deq1.emplace_back(r[i].d);
		deq2.emplace_back(r[i].l);
		deq2.emplace_back(r[i].r+1);
	}
	sort(deq1.begin(),deq1.end());
	deq1.erase(unique(deq1.begin(),deq1.end()),deq1.end());
	sort(deq2.begin(),deq2.end());
	deq2.erase(unique(deq2.begin(),deq2.end()),deq2.end());
	for(int i=1;i<=n;++i){
		opt.push_back({r[i].tim,lower_bound(deq2.begin(),deq2.end(),r[i].l)-deq2.begin()+1,lower_bound(deq1.begin(),deq1.end(),r[i].u)-deq1.begin()+1,lower_bound(deq1.begin(),deq1.end(),r[i].d)-deq1.begin()+1,r[i].c});
		opt.push_back({r[i].tim,lower_bound(deq2.begin(),deq2.end(),r[i].r+1)-deq2.begin()+1,lower_bound(deq1.begin(),deq1.end(),r[i].u)-deq1.begin()+1,lower_bound(deq1.begin(),deq1.end(),r[i].d)-deq1.begin()+1,-r[i].c});
	}
	sort(opt.begin(),opt.end(),[&](Option x,Option y){
		return x.x<y.x;
	});
	ST::build(1,1,deq1.size());
	cur = n,opcnt = 0;
	for(int i=1;i<=deq2.size();++i){
		while(opcnt<opt.size()&&opt[opcnt].x==i){
			if(opt[opcnt].tim<=cur)ST::add(1,1,deq1.size(),opt[opcnt].l,opt[opcnt].r,opt[opcnt].v);
			++opcnt;
		}
		while(cur&&ST::query(1,1,deq1.size(),1,deq1.size())>=X){
			ot3[cur] = deq2[i-1];
			if(deq2[i-1]>=r[cur].l&&deq2[i-1]<=r[cur].r) ST::add(1,1,deq1.size(),lower_bound(deq1.begin(),deq1.end(),r[cur].u)-deq1.begin()+1,lower_bound(deq1.begin(),deq1.end(),r[cur].d)-deq1.begin()+1,-r[cur].c);
			--cur;
		}
	}
	deq1.clear(),deq2.clear(),opt.clear();
	
	for(int i=1;i<=n;++i){
		deq1.emplace_back(r[i].u);
		deq1.emplace_back(r[i].d);
		deq2.emplace_back(r[i].l-1);
		deq2.emplace_back(r[i].r);
	}
	sort(deq1.begin(),deq1.end());
	deq1.erase(unique(deq1.begin(),deq1.end()),deq1.end());
	sort(deq2.begin(),deq2.end());
	deq2.erase(unique(deq2.begin(),deq2.end()),deq2.end());
	for(int i=1;i<=n;++i){
		opt.push_back({r[i].tim,lower_bound(deq2.begin(),deq2.end(),r[i].l-1)-deq2.begin()+1,lower_bound(deq1.begin(),deq1.end(),r[i].u)-deq1.begin()+1,lower_bound(deq1.begin(),deq1.end(),r[i].d)-deq1.begin()+1,-r[i].c});
		opt.push_back({r[i].tim,lower_bound(deq2.begin(),deq2.end(),r[i].r)-deq2.begin()+1,lower_bound(deq1.begin(),deq1.end(),r[i].u)-deq1.begin()+1,lower_bound(deq1.begin(),deq1.end(),r[i].d)-deq1.begin()+1,r[i].c});
	}
	sort(opt.begin(),opt.end(),[&](Option x,Option y){
		return x.x>y.x;
	});
	ST::build(1,1,deq1.size());
	cur = n,opcnt = 0;
	for(int i=deq2.size();i;--i){
		while(opcnt<opt.size()&&opt[opcnt].x==i){
			if(opt[opcnt].tim<=cur) ST::add(1,1,deq1.size(),opt[opcnt].l,opt[opcnt].r,opt[opcnt].v);
			++opcnt;
		}
		while(cur&&ST::query(1,1,deq1.size(),1,deq1.size())>=X){
			ot4[cur] = deq2[i-1];
			if(deq2[i-1]>=r[cur].l&&deq2[i-1]<=r[cur].r){
				ST::add(1,1,deq1.size(),lower_bound(deq1.begin(),deq1.end(),r[cur].u)-deq1.begin()+1,lower_bound(deq1.begin(),deq1.end(),r[cur].d)-deq1.begin()+1,-r[cur].c);
			}
			--cur;
		}
	}
	
	for(int i=1;i<=n;++i){
		if(ot1[i]==0) write("0\n");
		else write((ot2[i]-ot1[i]+1)*(ot4[i]-ot3[i]+1),'\n');
	}
	return 0;
}
```
:::
