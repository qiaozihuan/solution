容易有一个 $f(i,j)$ 表示子树 $i$ 价值和为 $j$ 的最小代价，显然可以表示为若干个绝对值函数之和，于是是下凸的，因而转移的 $(\min,+)$ 卷积可以闵可夫斯基和做。注意到从下到上只会叠加 $O(n)$ 个绝对值函数，因此差分值的绝对值是不超过 $n$ 的，只有 $O(n)$ 种差分值，直接维护区间即可，这样每次暴力跳祖先重构即可，复杂度 $O(2^nn+qn^2)$。

```cpp
const int N=20,Q=1e5+5,NN=3e5+5;

int n,q;
ll a[NN];
ll lb[NN],lv[NN];
vec<pll> dts[NN];
il void update(int x){
	vec<pll> dt;
	dts[x].clear();
	if(x<(1<<n-1)){
		lb[x]=lb[x<<1]+lb[x<<1|1];
		lv[x]=lv[x<<1]+lv[x<<1|1];
		for(auto p:dts[x<<1])dt.pub(p);
		for(auto p:dts[x<<1|1])dt.pub(p);
		sort(dt.begin(),dt.end(),[&](pll a,pll b){return a.sec<b.sec;});
		for(auto [len,v]:dt)if(dts[x].size()&&dts[x].back().sec==v)dts[x].back().fir+=len;else dts[x].pub(len,v);
		// cerr<<x<<" bf: "<<lb[x]<<" "<<lv[x]<<" :::::: \n";for(auto [len,v]:dts[x])cerr<<len<<" "<<v<<"\n";
	}else{
		lb[x]=-1e9,lv[x]=0;
		dts[x].pub(2e9,0);
	}
	lv[x]+=abs(lb[x]-a[x]);
	dt.swap(dts[x]),dts[x].clear();
	ll pre=lb[x];
	for(auto [len,v]:dt){
		if(pre+len<=a[x])dts[x].pub(len,v-1);
		else if(pre>a[x])dts[x].pub(len,v+1);
		else dts[x].pub(a[x]-pre,v-1),dts[x].pub(pre+len-a[x],v+1);
		pre+=len;
	}
	// cerr<<x<<" af: "<<lb[x]<<" "<<lv[x]<<" :::::: \n";for(auto [len,v]:dts[x])cerr<<len<<" "<<v<<"\n";
}
void dfs(int x=1,int l=1,int r=1<<n-1){
	if(l<r){
		int m=l+r>>1;
		dfs(x<<1,l,m),dfs(x<<1|1,m+1,r);
	}
	update(x);
}

void INIT(){}
void MAIN(){
	read(n);
	repl(i,1,1<<n)read(a[i]);
	dfs();
	read(q);
	rep(i,1,q){
		int x,v;read(x,v);
		a[x]=v;
		while(x>=1)update(x),x>>=1;
		ll ans=lv[1];
		for(auto [len,v]:dts[1])if(v<0)ans+=len*v;else break;
		put(ans);
	}
}
```
