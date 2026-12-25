# [P14379](https://www.luogu.com.cn/problem/P14379?lang=FUCKCCF)

思路：本文出现的 $\operatorname{mex}$ 均为正整数定义域下的 $\operatorname{mex}$。考虑将题意转化成求 $\sum_{i=1}^{n}\sum_{j=i+1}^{n}[\exists k\in [i,j),\operatorname{mex}(l,k) \ne \operatorname{mex}(k+1,r)]$。正难则反，考虑求不合法的区间然后用 $\frac{n(n-1)}{2}$ 减去不合法的区间即可。我们可以把 $k$ 移到 $i$，这样 $\operatorname{mex}$ 只有 $1,2$。考虑什么时候 $\operatorname{mex}$ 相等：

1. 当区间中不存在 $1$ 时，$\operatorname{mex}$ 一定相等。
2. 当 $i,j$ 为 $1$，且序列中不存在 $2$ 时，$\operatorname{mex}$ 相等。

用 set 维护 $1$ 和 $2$ 的位置，用树状数组维护 $1$ 的个数。代码有点长但很好调，没有细节。时间复杂度 $\mathcal{O}(n\log n)$。

### code

```cpp
int n,q;
int a[N];
set<int> s1,s2;
struct Fenwick{
	int t[N];
	inline void add(int x,int v){
		for(;x<=n+1;x+=lowbit(x)) t[x]+=v;
	}
	inline int query(int x){
		int res=0;
		for(;x;x-=lowbit(x)){
			res+=t[x];
		}
		return res;
	}
}BIT;
inline void solve(){
	read(n,q);
	ll ans=1ll*n*(n-1)/2;
	for(int i=1;i<=n;++i){
		read(a[i]);
		if(a[i]==1) s1.insert(i),BIT.add(i,1);
		if(a[i]==2) s2.insert(i);
	}	
	s1.insert(0),s1.insert(n+1);
	s2.insert(0),s2.insert(n+1);
	int last=0;
	for(auto val:s1){
		if(!val) continue;
		ans-=1ll*(val-last-1)*(val-last-2)/2;
		last=val;
	}
	last=0;
	for(auto val:s2){
		if(!val) continue;
		int temp=BIT.query(val)-BIT.query(last);
		ans-=1ll*temp*(temp-1)/2;
		last=val;
	}
	for(int i=1;i<=q;++i){
		int x,v;
		read(x,v);
		//cout<<"-------------------"<<endl;
		if(a[x]==v){
			write(ans);
			putchar('\n');
			continue;
		}
		if(a[x]==1){
			auto it=s2.lower_bound(x);
			auto itr=it,itl=it;
			--itl;
			int temp=BIT.query(*itr)-BIT.query(*itl);
			ans+=1ll*temp*(temp-1)/2;
			BIT.add(x,-1);
			temp=BIT.query(*itr)-BIT.query(*itl);
			ans-=1ll*temp*(temp-1)/2;
			it=s1.lower_bound(x);
			itl=it;
			itr=it;
			--itl;
			++itr;
			ans+=1ll*(*(itr)-*(it)-1)*(*itr-*it-2)/2;
			ans+=1ll*(*(it)-*(itl)-1)*(*it-*itl-2)/2;
			ans-=1ll*(*itr-*itl-1)*(*itr-*itl-2)/2;
			s1.erase(it);
		}
		if(a[x]==2){
			auto it=s2.lower_bound(x);
			auto itl=it,itr=it;
			++itr,--itl;
			int temp=BIT.query(*itr)-BIT.query(*it);
			ans+=1ll*temp*(temp-1)/2;
			temp=BIT.query(*it)-BIT.query(*itl);
			ans+=1ll*temp*(temp-1)/2;
			temp=BIT.query(*itr)-BIT.query(*itl);
			ans-=1ll*temp*(temp-1)/2;
			s2.erase(it);
		}
		a[x]=v;
		//cout<<ans<<endl;
		if(v==1){
			auto it=s2.lower_bound(x);
			auto itl=it,itr=it;
			--itl;
			//cout<<*itr<<' '<<*itl<<endl;
			int temp=BIT.query(*itr)-BIT.query(*itl);
			ans+=1ll*temp*(temp-1)/2;
			BIT.add(x,1);
			//cout<<ans<<endl;
			temp=BIT.query(*itr)-BIT.query(*itl);
			ans-=1ll*temp*(temp-1)/2;
			//cout<<ans<<endl;
			it=s1.lower_bound(x);
			itl=it;
			itr=it;
			--itl;
			//cout<<*itl<<' '<<*itr<<endl;
			ans+=1ll*(*(itr)-*(itl)-1)*(*itr-*itl-2)/2;
			ans-=1ll*(*itr-x-1)*(*itr-x-2)/2;
			ans-=1ll*(x-*itl-1)*(x-*itl-2)/2;
			s1.insert(x);
		}
		if(v==2){
			auto it=s2.lower_bound(x);
			auto itl=it,itr=it;
			--itl;
			int temp=BIT.query(*itr)-BIT.query(*itl);
			ans+=1ll*temp*(temp-1)/2;
			temp=BIT.query(x)-BIT.query(*itl);
			ans-=1ll*temp*(temp-1)/2;
			temp=BIT.query(*itr)-BIT.query(x);
			ans-=1ll*temp*(temp-1)/2;
			s2.insert(x);
		}
		write(ans);
		putchar('\n');
	}
}
```
