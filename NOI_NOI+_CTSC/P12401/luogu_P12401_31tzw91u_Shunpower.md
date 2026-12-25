容易发现的是，我们的合法子区间一定产生自对称层的极长区间，考虑如果中间有非对称层就直接倒闭了，而对称层的极长区间内部任取。所以我们可以轻易获得 $63$ 分：等价于单点修改或没有修改，所以使用线段树维护极长 $0$ 区间的长度的 $\sum \frac{n(n+1)}{2}$ 即可。

进一步地，考虑每一层进行桶哈希，然后维护每一层两侧的哈希之差，那么一次变化相当于一个层区间的哈希同时加上一个数再取模。我们同样只需要找出极长 $0$ 区间的长度的 $\sum \frac{n(n+1)}{2}$。分块加哈希表可以做到 $\mathcal O(q\sqrt V)$，但是很遗憾，哈希表常数太大了，拼尽全力卡常无法进入 $2$ 秒。

考虑不用哈希刻画这个回文状物，因为我们这里实际上比回文弱太多了，我们甚至写的是桶哈希。所以我们实际上只需维护每一层上不合法的位置数量（即对称差），那么每次只需要对 $\mathcal O(1)$ 个区间的这玩意进行 $\pm 1$，同样是查询极长 $0$ 区间的长度的 $\sum \frac{n(n+1)}{2}$。

考虑经典 trick from [CF997E Good Subsegments](https://codeforces.com/problemset/problem/997/E)，我们不好在别的操作的同时维护值为 $0$ 处位置的信息，但是我们可以方便地在线段树上维护最小值处位置的信息，而 $0$ 就是所维护的变量最小值，并且我们当然不会进行不合法的操作。所以我们这里也同样用线段树维护最小值信息即可。

时间复杂度 $\mathcal O(q\log V)$。

```cpp
int n,q;
int v[N],mx;
int dif[N];
ll C(int x){
	return 1ll*x*(x+1)/2;
}
struct Info{
	int pre,suf,minn,len;
	ll sum;
	friend Info operator+(Info x,Info y){
		if(x.minn==y.minn){
			return {
				x.pre+(x.pre==x.len?y.pre:0),
				y.suf+(y.suf==y.len?x.suf:0),
				x.minn,
				x.len+y.len,
				x.sum+y.sum-C(x.suf)-C(y.pre)+C(x.suf+y.pre)
			};
		}
		else if(x.minn<y.minn){
			return {x.pre,0,x.minn,x.len+y.len,x.sum};
		}
		else{
			return {0,y.suf,y.minn,x.len+y.len,y.sum};
		}
	}
	friend Info operator*(Info x,int y){
		x.minn+=y;
		return x;
	}
	friend void operator+=(Info &x,Info y){
		x=x+y;
	}
	friend void operator*=(Info &x,int y){
		x=x*y;
	}
} k[N<<2];
int t[N<<2];
void pushdown(int p){
	if(t[p]){
		k[p<<1]*=t[p],k[p<<1|1]*=t[p];
		t[p<<1]+=t[p],t[p<<1|1]+=t[p];
		t[p]=0;
	}
}
#define mid (l+r>>1)
void build(int p,int l,int r){
	if(l==r){
		k[p]={1,1,dif[l],1,1};
		return;
	}
	build(p<<1,l,mid);
	build(p<<1|1,mid+1,r);
	k[p]=k[p<<1]+k[p<<1|1];
}
void modify(int p,int l,int r,int ml,int mr,int x){
	if(ml<=l&&r<=mr){
		k[p]*=x;
		t[p]+=x;
		return;
	}
	pushdown(p);
	if(ml<=mid) modify(p<<1,l,mid,ml,mr,x);
	if(mid<mr) modify(p<<1|1,mid+1,r,ml,mr,x);
	k[p]=k[p<<1]+k[p<<1|1];
}
// Info query(int p,int l,int r,int ml,int mr){
// 	if(ml<=l&&r<=mr) return k[p];
// 	pushdown(p);
// 	if(ml<=mid&&mid<mr) return query(p<<1,l,mid,ml,mr)+query(p<<1|1,mid+1,r,ml,mr);
// 	else if(ml<=mid) return query(p<<1,l,mid,ml,mr);
// 	else return query(p<<1|1,mid+1,r,ml,mr);
// }
#undef mid
int main(){
#ifdef Shun
	freopen(".in","r",stdin);
	freopen(".out","w",stdout);
#endif
	ios::sync_with_stdio(false);
	cin>>n>>q;
	fr1(i,1,n) cin>>v[i],mx=max(mx,v[i]);
	fr1(i,1,n>>1){
		dif[min(v[i],v[n-i+1])+1]++;
		dif[max(v[i],v[n-i+1])+1]--;
	}
	fr1(i,1,mx) dif[i]+=dif[i-1];
	build(1,1,mx);
	cout<<(k[1].minn==0?k[1].sum:0)<<'\n';
	while(q--){
		int x,h;
		cin>>x>>h;
		if(v[x]>h){
			if(v[x]<=v[n-x+1]) modify(1,1,mx,h+1,v[x],1);
			else{
				if(h>=v[n-x+1]) modify(1,1,mx,h+1,v[x],-1);
				else{
					modify(1,1,mx,v[n-x+1]+1,v[x],-1);
					modify(1,1,mx,h+1,v[n-x+1],1);
				}
			}
			v[x]=h;
		}
		else if(v[x]<h){
			if(v[x]>=v[n-x+1]) modify(1,1,mx,v[x]+1,h,1);
			else{
				if(h<=v[n-x+1]) modify(1,1,mx,v[x]+1,h,-1);
				else{
					modify(1,1,mx,v[n-x+1]+1,h,1);
					modify(1,1,mx,v[x]+1,v[n-x+1],-1);
				}
			}
			v[x]=h;
		}
		cout<<(k[1].minn==0?k[1].sum:0)<<'\n';
	}
	ET;
}
//ALL FOR Zhang Junhao.
```
