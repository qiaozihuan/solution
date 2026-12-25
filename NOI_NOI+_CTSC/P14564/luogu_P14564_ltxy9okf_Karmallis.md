::::info[失败的人生是怎样的？]
模拟赛的时候把一个 `a[i]` 打成了 `b[i]`。

100pts -> 40pts。
::::

双押的转移是平凡的，所以先说说单押的情况。

每次移动之后，移动的那只手一定位于对应位置，因此加入我们把“本次移动的手是左手还是右手”设定为一维就可以压掉移动的手具体在哪里的状态。

考虑剩下的一维转移，发现：

- 如果上次动的手和本次相同，那么可以直接继承上次的状态；

- 否则，产生一个本质不同的新状态。

由于找到最优状态是一个前后缀最大值问题所以比较方便的方法是直接用单修区 min 线段树滚动掉，由于操作次数是 $O(m)$ 的所以总复杂度是 $O(m\log n)$，空间线性。

双押的情况直接分讨即可。

::::success[AC Code]
```cpp
#include<bits/stdc++.h>
using namespace std;using ull=unsigned long long;using ll=long long;mt19937_64 rnd(time(0));
#define lowbit(x) ((x)&-(x))

constexpr ll inf=0x3f3f3f3f3f3f3f3f;

template<int N> struct segment_tree{ //range min
	static constexpr int M=1<<__lg(N)+1,K=M<<1;
	ll a[K];
	ll add;
	stack<int> hist;
	segment_tree(){
		memset(a,0x3f,sizeof(a));
		add=0;
	}
	inline void pushup(int x){
		a[x]=min(a[x<<1],a[x<<1|1]);
	}
	void ins(int x,ll k){
		hist.push(x);
		a[x+=M]=k-add;
		while(x>>=1) pushup(x);
	}
	void gp(ll k){
		add+=k;
	}
	ll rmq(int l,int r){
		l+=M,r+=M;
		ll res=inf;
		for(int i=l,j;i<=r;i+=1<<j){
			j=__builtin_ctz(i|1<<__lg(r+1-i));
			res=min(res,a[i>>j]);
		}
		return res+add;
	}
	void clr(){
		while(hist.size()){
			int x=hist.top();
			hist.pop();
			a[x+=M]=inf;
			while(x>>=1) a[x]=inf;
		}
		add=0;
	}
};

constexpr int N=3e5+9;
int c,n,m,a[N],b[N],li=0; //li: last id
ll da[N],ans=inf; //dual-ans
segment_tree<N*3> f[2],g[2];
// f: left hand 
// 0/1: using offset system -i and +i

void ins(segment_tree<N*3>* tr,int i,ll k){
	tr[0].ins(i,k-i);
	tr[0].ins(n+i,k-n-i);
	tr[0].ins(n+n+i,k-n-n-i);
	tr[1].ins(i,k+i);
	tr[1].ins(n+i,k+n+i);
	tr[1].ins(n+n+i,k+n+n+i);
	
}

ll que(segment_tree<N*3>* tr,int i){
	return min(n+i+tr[0].rmq(1,n+i),tr[1].rmq(n+i,n*3)-n-i);
}

void gp(segment_tree<N*3>* tr,ll k){
	tr[0].gp(k);
	tr[1].gp(k);
}

void clr(segment_tree<N*3>* tr){
	tr[0].clr();
	tr[1].clr();
}

inline int dis(int x,int y){
	if(x>y) swap(x,y);
	return min(y-x,x+n-y);
}

signed main(){
//	freopen("circle.in","r",stdin);
//	freopen("circle.out","w",stdout);
	cin.tie(0)->sync_with_stdio(0);
	cin>>c>>n>>m;
	for(int i=1,x,y;i<=m;i++){
		cin>>x>>y;
		if(a[x]){
			b[x]=y;
		}
		else{
			a[x]=y;
		}
	}
	a[0]=1,b[0]=n;
	for(int i=1;i<=m;i++){
		if(!a[i]) continue;
		if(b[li]){ //last is dual
			if(b[i]){ //this is dual
				da[i]=da[li]+min(dis(a[i],a[li])+dis(b[i],b[li]),dis(a[i],b[li])+dis(b[i],a[li]));
			}
			else{ //this is not dual
				//it doesn't matter which hand it truly is
				ins(f,b[li],da[li]+dis(a[li],a[i])); //move left to the spot
				ins(g,a[li],da[li]+dis(b[li],a[i])); //move right to the spot
			}
		}
		else{
			if(b[i]){ //this is dual
				ll res=inf;
				//l->l r->r
				res=min(res,dis(a[li],a[i])+que(f,b[i])); //from f
				res=min(res,dis(a[li],b[i])+que(g,a[i])); //from g
				//l->r r->l
				res=min(res,dis(a[li],b[i])+que(f,a[i]));
				res=min(res,dis(a[li],a[i])+que(g,b[i]));
				da[i]=res;
				clr(f),clr(g); 
			}
			else{ //this is not dual
				ll x,y;
				x=que(g,a[i]); //move l from r
				y=que(f,a[i]); //move r from l
				gp(f,dis(a[i],a[li])); //move l from l
				gp(g,dis(a[i],a[li])); //move r from r	
				ins(f,a[li],x);
				ins(g,a[li],y);
			}
		}
		li=i;
	}
	if(b[li]){ //last is dual
		ans=da[li];
	}
	else{
		for(int i=1;i<=n;i++){
			ans=min(ans,que(f,i)); //last is left
			ans=min(ans,que(g,i)); //last is right
		}
	}
	cout<<ans;
	return 0;
}
```

::::
