[题目链接](https://www.luogu.com.cn/problem/P11896)

刚进来就被题目吓哭了。但仔细读完题目发现其实没有那么麻烦。将每个噪音随传播距离而改变的关系可以列为函数。  
那么求某个点 $i$ 收到的最大噪音就是求所有函数的最大值。  
不考虑降噪的情况下： 

$$
y=j-a_k \times \operatorname{abs}(i-k)
$$

再对函数进行分讨去掉绝对值就可以变为两条线段：

$$
y=j-a_k \times i + a_k \times k(i>k)
$$  

$$
y=j-a_k \times k + a_k \times i(i<k)
$$  

显然可以直接上李超树，其中 $b=j-a_k\times k$。

那么考虑降噪呢？  
显然也只是变成了至多四条线段而已，式子很好推。  
使用set维护每个降噪点的前驱后继即可。  
PS：记得和 $0$ 取 $\max$ 或者初始插入一条全为 $0$ 的直线。

::::info[code：]{open}
  ```cpp
#include<bits/stdc++.h>
using namespace std;
#define inf 1000000000
#define N 2000010
#define int long long
int tot,id[N],n,m;
int a[N];
struct seg {
	int k,b;
	int clac(int x) {
		return k*x+b;
	}
} p[N];
void change(int u,int l,int r,int L,int R,int q) {
	if(!q) return ;
	if(L>r||l>R) return ;
	int mid=l+r>>1;
	if(L<=l&&r<=R) {
		if(p[id[u]].clac(mid)<p[q].clac(mid)) swap(q,id[u]);
		if(l==r) return ;
		if(p[q].clac(l)>p[id[u]].clac(l)) change(u<<1,l,mid,L,R,q);
		if(p[q].clac(r)>p[id[u]].clac(r)) change(u<<1|1,mid+1,r,L,R,q);
	} else {
		if(L<=mid) change(u<<1,l,mid,L,R,q);
		if(mid<R) change(u<<1|1,mid+1,r,L,R,q);
	}
}
int query(int u,int l,int r,int k) {
	int res=p[id[u]].clac(k);
	if(l==r) return res;
	int mid=l+r>>1;
	if(k<=mid) res=max(res,query(u<<1,l,mid,k));
	else res=max(res,query(u<<1|1,mid+1,r,k));
	return res;
}
set<int> st;
int get_pre(int i) {
	auto it=st.lower_bound(i);
	it--;
	return *it;
}
int get_bck(int i) {
	auto it=st.upper_bound(i);
	return *it;
}
signed main() {
	cin>>n>>m;
	st.insert(-inf);
	st.insert(inf);
	for(int i=1; i<=n; i++) {
		cin>>a[i];
	}
	for(int i=1; i<=n; i++) {
		int b;
		cin>>b;
		if(b) {
			st.insert(i);
		}
	}
	int lst=0;
	p[0]= {0,0};
	while(m--) {
		int op,x,y;
		cin>>op;
		if(op==1) {
			cin>>x>>y;
			x=(x+lst-1)%n+1;
			if(st.find(x)!=st.end()) {
				st.erase(x);
			}
			int pre=get_pre(x);
			int bck=get_bck(x);
			if(pre!=-inf) {
				p[++tot]= {a[x],y-a[x]*x};
				change(1,1,n,pre,x,tot);
				p[++tot] = {2*a[x], y - a[x]*x - a[x]*pre};
				change(1,1,n,1,pre,tot);
			} else {
				p[++tot]= {a[x],y-a[x]*x};
				change(1,1,n,1,x,tot);
			}
			if(bck!=inf) {
				p[++tot]= {-a[x],y+a[x]*x};
				change(1,1,n,x,bck,tot);
				p[++tot] = {-2*a[x], y + a[x]*x + a[x]*bck};
				change(1,1,n,bck,n,tot);
			} else {
				p[++tot]= {-a[x],y+a[x]*x};
				change(1,1,n,x,n,tot);
			}
		} else if(op==2) {
			cin>>x;
			x=(x+lst-1)%n+1;
			cout<<(lst=query(1,1,n,x))<<endl;
		} else {
			cin>>x;
			x=(x+lst-1)%n+1;
			st.insert(x);
		}
	}
}
```

::::
